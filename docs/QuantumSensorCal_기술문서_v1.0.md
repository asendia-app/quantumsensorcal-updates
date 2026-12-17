# QuantumSensorCal 기술 문서 (v1.0) — 사내 전용

> [!CAUTION]
> **보안 등급: 사내 전용 (Confidential)**
> 본 문서는 사내 개발·유지보수 엔지니어 전용 기술 문서입니다. 내부 2×2 복소 보정 행렬 알고리즘, Q20 양자화 규칙, Advanced 펌웨어 프로토콜 연동 상세를 포함하므로 **외부 반출 및 고객사 배포를 엄격히 금지**합니다.

| 항목 | 내용 |
|---|---|
| 문서 버전 / 작성일 | v1.0 / 2026-12-03 |
| 대상 독자 | 사내 SW 개발자, 펌웨어·장비 연동 엔지니어, QA 담당자 |
| 대상 솔루션 | `QuantumSensorCal/QuantumSensorCal.sln` (`.NET 9.0` / WPF, VS 2022 호환) |
| 저장소 | `Quantum_Sensor_Calibration&Verification` (`main`) |
| 관련 문서 | `docs/RFM_Sensor_Calibration_Verification_사양정리_v0.4.md`, `docs/QuantumSensorCal_사용자_매뉴얼_v1.0.md`, `docs/HANDOFF_CONTEXT.md` |

---

## 1. 솔루션 아키텍처 및 프로젝트 구성

### 1.1 전체 계층 구조

```text
+--------------------------- QuantumSensorCal.App (WPF, net9.0-windows) ---------------------------+
|  MainWindow.xaml / App.xaml  <-->  ViewModels (CommunityToolkit.Mvvm)                            |
|  Controls/RfChartControls.cs (HiDPI DrawingContext 벡터 차트)                                    |
|  Services/AppServices.cs (SettingsStore, RecipeCatalogService, RunService)                       |
+-----------------------------------------------+--------------------------------------------------+
                                                | DI (Microsoft.Extensions.Hosting)
+-----------------------------------------------v--------------------------------------------------+
|  QuantumSensorCal.Core (net9.0, UI/장비/외부 패키지 무의존)                                      |
|  Devices/ | Model/ | Numerics/ | Recipes/ | Sequencing/ | Steps/ | Verification/ | Calculation/  |
+------------------+----------------------------+----------------------------+---------------------+
                   |                            |                            |
+------------------v---------------+ +----------v------------------+ +-------v---------------------+
|  QuantumSensorCal.Hardware       | | QuantumSensorCal.Calculation| | QuantumSensorCal.Reporting  |
|  Real/RealEquipmentAdapters.cs   | | CSharpCalibrationCalculator | | ExcelRunReportWriter        |
|  Simulation/SimulatedBench.cs    | | PythonCalibrationCalculator | | PdfCertificateWriter (1.4)  |
+------------------+---------------+ | RawLogWorkbook (ClosedXML)  | +-----------------------------+
                   |                 +-----------------------------+
  +----------------+----------------+----------------+----------------+
  | Drivers/AMC600 | AMC400Modbus   | AGC7100        | Instruments    | (레거시 소스 링크)
  +----------------+----------------+----------------+----------------+
```

### 1.2 프로젝트 및 NuGet 패키지 목록

공통 빌드 속성(`Directory.Build.props`): `TargetFramework = net9.0`, `Nullable = enable`, `ImplicitUsings = enable`, `LangVersion = latest`, `Version = 0.1.0`.

| 프로젝트 | TargetFramework | 주요 역할 | 프로젝트 참조 | NuGet 패키지 |
|---|---|---|---|---|
| `QuantumSensorCal.Core` | `net9.0` | 도메인 모델, 장비 인터페이스, 시퀀스 엔진, S-Param/검증 수학, 세션 아카이브 | 없음 | 없음 |
| `QuantumSensorCal.Calculation` | `net9.0` | Pure C# 2×2 OSL 엔진, Python CLI 브리지, Raw 워크북(A~AI) 입출력 | `Core` | `ClosedXML 0.105.0` |
| `QuantumSensorCal.Hardware` | `net9.0` | 실장비 5종 어댑터(`DeviceConnectionManager`), 시뮬레이터(`SimulatedBench`) | `Core`, 드라이버 4종 | `System.IO.Ports 9.0.0`, `NModbus 3.0.81`, `NModbus.Serial 3.0.81` |
| `QuantumSensorCal.Reporting` | `net9.0` | Excel 검증 리포트(ClosedXML), 무의존성 순수 PDF 1.4 성적서 생성기 | `Core` | `ClosedXML 0.105.0` |
| `QuantumSensorCal.App` | `net9.0-windows` | WPF 6탭 UI, MVVM ViewModel, HiDPI 벡터 차트, DI 호스트 | `Core`, `Calculation`, `Hardware`, `Reporting` | `CommunityToolkit.Mvvm 8.4.0`, `Microsoft.Extensions.Hosting 9.0.0`, `System.IO.Ports 9.0.0`, `NModbus 3.0.81`, `NModbus.Serial 3.0.81` |
| `Drivers/AMC600` 외 3종 | `net9.0` | 기존 `SensorVerificationProgram/` 드라이버 소스를 SDK 스타일로 링크 | 없음 | `NModbus`, `System.IO.Ports` (필요 프로젝트) |
| `QuantumSensorCal.Tests` | `net9.0` | 단위 테스트, Python 대비 Q20 Golden 일치성, 시퀀스·PDF 보안 통합 테스트 | 전체 | `xUnit` |

---

## 2. 도메인 모델 · 장비 인터페이스 · 시퀀스 엔진

### 2.1 장비 추상화 인터페이스 (`Core/Devices/Devices.cs`)

| 인터페이스 | 대상 장비 | 핵심 메서드 |
|---|---|---|
| `IDutMatcher` | RFM (DUT) | `SetAutoMatchingAsync`, `MoveToAsync`, `GetPositionAsync`, `IsTunedAsync`, `ReadSnapshotAsync`, `SetRawModeAsync`, `ReadCoefficientsAsync`, `WriteCoefficientsAsync`, `CommitCoefficientsAsync` |
| `IDummyLoad` | DDL | `MoveToAsync`, `GetPositionAsync` |
| `IRfSource` | RFG / UnityX 내장 RF | `SetPowerAsync`, `SetOutputAsync`, `IsOutputOnAsync` |
| `IVna` | VNA | `MeasureImpedanceAsync` (S11 → 복소 임피던스 `R + jX`) |
| `IRfPowerSensor` | Bird 4421A | `MeasurePowerWattsAsync`, `ZeroAsync` |
| `IRfPathSwitch` | 경로 전환 | `SelectAsync(RfPath)` — 현장 기본 구현은 `ManualRfPathSwitch(IOperatorPrompt)` |

### 2.2 장비 연결 게이트 (`DeviceConnectionGate`)

`DeviceConnectionGate.GetRequiredDevices(runInputCal, runInputVer, runOutputCal, runOutputVer, useInternalRfGenerator)`는 선택된 단계에 따라 필수 장비 집합을 계산한다.

- 공통(1개 이상 선택 시): `DeviceKind.Rfm`, `DeviceKind.Ddl`
- 외부 RFG 사용 시(`!useInternalRfGenerator`): `DeviceKind.Rfg`
- Input 단계 선택 시(`runInputCal || runInputVer`): `DeviceKind.Vna`
- Input Cal 선택 시(`runInputCal`): `DeviceKind.PowerSensor`

### 2.3 시퀀스 엔진 및 RF 안전 보장 (`Core/Sequencing/`)

- **`CalibrationSequence`**: `CreateSteps(recipe)`로 `PrepareStep(S0)` + 활성화된 `InputCalibrationStep(S1)`, `InputVerificationStep(S2)`, `OutputCalibrationStep(S3)`, `OutputVerificationStep(S4)`, `PowerLinearityStep(S5)`를 생성하고, `SequenceRunner.RunAsync` 실행 후 `run.json`, `.qscal.json`, `final_calibration_params.json`, `verification_report.xlsx`, PDF 성적서 생성 및 NAS 동기화를 수행한다.
- **중간 세션 증분 저장**: `SequenceRunner`는 각 단계 종료 직후 `SessionArchiveService.SaveSession`을 호출하여 중단/실패 시에도 이전 완료 단계를 보존한다. 실패(`Failed`) 또는 중단(`Aborted`) 발생 시 남은 단계는 `Skipped` 처리한다.
- **`RfSafetyGuard`**:
  - `TurnOnAsync`: `dut.ReadSnapshotAsync`에서 `InterlockStatus == 0`을 검증한 뒤 `rf.SetOutputAsync(true)` 및 `Wait.UntilAsync(IsOutputOnAsync)` 확인.
  - `WithRfOnAsync`: `try / finally`에서 취소 토큰과 무관하게 `TurnOffAsync(CancellationToken.None)` 실행.
  - `SequenceRunner.RunAsync`의 `finally`에서 `ctx.Rf.EnsureOffAsync()`를 재확인하고 실패 시 최종 판정을 `Fail`로 강제.
- **실시간 UI 이벤트 (`IRunProgressSink`)**: `OnChannelChanged(path, clearDisplay)`, `OnTelemetry(snapshot)`, `OnSmithPoint(path, kind, gamma, outOfSpec)`, `OnVerificationPoint(path, current, total, point)`. S3 Output Cal 진입 시 `OnChannelChanged(SensorPath.Output, clearDisplay: true)`를 발생시켜 대시보드 차트와 계측 표시를 Output 전용으로 전환한다.

---

## 3. 2×2 복소 보정 행렬 알고리즘 및 Q20 양자화 (`CSharpCalibrationCalculator.cs`)

`CSharpCalibrationCalculator`는 기존 Python 스크립트(`run_cal.py`, `run_input_osl_cal.py`, `run_output_osl_cal.py`)의 수학 로직을 순수 C#으로 1:1 이식한 기본 계산 엔진이다(`UsePureCSharpCalculator = true`).

### 3.1 Raw 공분산 통계 입력 (`RawLogColumns`)

Raw 통계 출력 모드에서 펌웨어가 출력하는 4개 통계값 `(PV, PJ, CRe, CIm)`은 기존 35열(A~AI) 로그 레이아웃의 고정 열에 매핑된다.

| 센서 경로 | `PV` (전압 전력) | `PJ` (전류 전력) | `CRe` (상관 실수부) | `CIm` (상관 허수부) |
|---|---|---|---|---|
| **Input** | G열 (`InputForwardPower`, 6) | H열 (`InputReflectedPower`, 7) | O열 (`InputResistance`, 14) | P열 (`InputReactance`, 15) |
| **Output** | Q열 (`Output1Vrms`, 16) | R열 (`Output1Irms`, 17) | U열 (`Output1Resistance`, 20) | V열 (`Output1Reactance`, 21) |

- 추가 기준 열: `AG (32) = StdRe (R)`, `AH (33) = StdIm (X)`, `AI (34) = InputPower (W, Load 블록 기준 전력)`.
- 블록 크기: 기본 `SamplesPerStandard = 8`. 각 블록의 8샘플 평균 공분산 `CovStats(CRe, CIm, PV, PJ)`을 산출한다.

### 3.2 사영 보정 행렬 산출 (Input 3점 vs Output N ≥ 4점)

1. **주방향 고유벡터 추출 (`PrincipalDirection`)**:
   - 2×2 Hermitian 공분산 행렬 `[[PV, C], [C*, PJ]]`의 최대 고유값 `λ_max = 0.5 * (PV + PJ + sqrt((PV - PJ)^2 + 4|C|^2))`에 대응하는 단위 고유벡터 `(m_v, m_j)`를 구한다.
   - 기준 임피던스 `Z_k`로부터 정규화 기준 방향 `(r_v, r_j) = (Z_k / Z0, 1)`을 구성한다.
   - 각 표준 `k`는 미지 응답 행렬 원소 `resp = [r00, r01, r10, r11]`에 대한 동차 선형 방정식 `[m_j·r_v, m_j·r_j, -m_v·r_v, -m_v·r_j] · resp = 0`을 제공한다.
2. **Input (3표준: Open / Short / Load) — `CalculateMatrix3`**:
   - 3×4 정규화 행렬의 3×3 여인수(Minor) 행렬식(`HomogeneousNullVector`)으로 영공간 단위 벡터 `respUnit`을 직접 해석적으로 구하고, 3개 표준의 공분산 최소자승 이득을 곱한 뒤 2×2 역행렬 `M = inv(resp)`을 산출한다.
   - 전역 위상 게이지 고정: `gauge = exp(-j · arg(M[0]))`를 곱해 `Cvv`를 양의 실수로 정렬한다.
3. **Output (N ≥ 4 부하) — `CalculateProjectiveMatrixMulti`**:
   - N×4 행렬 `A`에 대해 `H = A^H · A` (4×4 Hermitian)를 구성하고, 이를 8×8 실수 대칭 행렬 `[[Re(H), -Im(H)], [Im(H), Re(H)]]`로 변환한 뒤 **8×8 Jacobi 고유값 분해(`SmallestRightSingularVector4`, 최대 500회 반복, 수렴 기준 `1e-15`)**로 최소 특이벡터를 구한다.
   - 역행렬 및 위상 게이지 고정을 동일하게 적용한다.

### 3.3 절대 스케일(전력/공분산) 앵커링

| 경로 | 우선순위 및 앵커링 방식 | 수식 |
|---|---|---|
| **Input** | Load 블록 기준 전력 (`AnchorMatrixToLoad`) | 보정 후 공분산 `CRe_cal`이 `P_load · Z0`와 일치하도록 `gain = sqrt((P_load · Z0) / CRe_cal)` 적용 |
| **Output (1순위)** | 전 블록 Calculate V/I/Phase 존재 시 (`AnchorMatrixToCovariances`) | 기준 벡터 `(Vrms·e^(j·Phase), Z0·Irms)` 공분산과 보정 공분산 간 가중 최소자승 이득 산출 |
| **Output (2순위)** | AI 전력 존재 시 (`AnchorMatrixToPowers`) | 다중 블록 전력 비율 최소자승 이득 산출 |
| **Output (3순위)** | 폴백 (`AnchorMatrixToLoad`) | 마지막 블록 기준 `3000 W · Z0` |

### 3.4 Q20 양자화 및 출력 포맷

물리 행렬 4개 복소 원소 `M = [Cvv, Cvi, Civ, Cii]`에 대해 아래 규칙으로 signed 24-bit Q20 정수 8개를 생성한다.

- **Divisor**: Input 기본 `1024`, Output 기본 `2048` (레시피 `CoefficientDivisor`).
- **양자화 (`QuantizeQ20`)**:
  ```text
  scaled = M_k / divisor
  q20 = (int)Math.Round(scaled * 2^20, MidpointRounding.ToEven)   // Python round()와 비트 단위 일치
  허용 범위: -2^23 (-8,388,608) <= q20 <= 2^23 - 1 (+8,388,607)
  ```
- **8개 배열 순서**: `[Cvv.Re, Cvv.Im, Cvi.Re, Cvi.Im, Civ.Re, Civ.Im, Cii.Re, Cii.Im]`.
- **24-bit Hex 표기**: `CoefficientSet.ToHex24(val)` → `24'h{val & 0xFFFFFF:X6}`.

### 3.5 사전 품질 진단 지표 (`EvaluateSuitability`)

| 지표 | 산출 방식 | `GOOD` | `CHECK` | `POOR` |
|---|---|---|---|---|
| **Purity** | `0.5 * (PV + PJ + disc) / (PV + PJ)` | `min ≥ 0.99`, `max ≤ 1.001` | `min ≥ 0.95`, `max ≤ 1.01` | 범위 외 |
| **Max Repeatability** | 블록 내 샘플별 공분산 Frobenius 상대 편차의 RMS | `≤ 2.0%` | `≤ 10.0%` | `> 10.0%` |
| **Min Separation** | 표준 주방향 쌍 간 `min(1, |v_i·j_k - j_i·v_k|)` 최솟값 | `≥ 0.10` | `≥ 0.03` | `< 0.03` |
| **Condition Number** | 2×2 행렬 최대/최소 특이값 비 `σ_max / σ_min` | `≤ 10.0` | `≤ 100.0` | `> 100.0` |
| **Max Q20 Residual** | 양자화 행렬 적용 임피던스 `|Z_q - Z_cal| / max(1, |Z_cal|)` | `≤ 2.0%` | `≤ 10.0%` | `> 10.0%` |

---

## 4. S-Parameter 2단계 탐색 및 검증 수학

### 4.1 S-Parameter CSV 및 출력 임피던스 역산 (`Core/Numerics/SParameterMapService.cs`)

- **CSV 포맷 (10열)**: `LOAD, TUNE, S11R, S11I, S21R, S21I, S12R, S12I, S22R, S22I` (헤더 행 자동 건너뜀).
- **캐스케이드 입력 반사계수**:
  ```text
  Γ_in = S11 + (S12 · S21 · Γ_L) / (1 - S22 · Γ_L)
  ```
- **고정 DDL 부하 임피던스 역산 (`ComputeOutputImpedance`)**:
  ```text
  Γ_L = (Γ_in - S11) / (S12 · S21 + S22 · (Γ_in - S11))
  Z_load = Z0 · (1 + Γ_L) / (1 - Γ_L)
  ```
  (기존 `SensorTestSequence.cs`의 `sGamma = 0` 고정 버그를 수정하여 실제 VNA 측정 임피던스를 반영.)
- **Coarse / Fine OSL 탐색**:
  - `FindInputOslCandidates`: Load(`|Z - 50|` 최소), Open(`|X| ≤ max(1, 0.15·R)` 중 `R` 최대), Short(`|X| ≤ 5.0 Ω` 중 `R` 최소) 후보와 3점 분리도(`min(|Γ_i - Γ_j| / 2)`) 산출.
  - `RefineStandardWithVnaAsync`: 후보 중심 주변 `(2·gridRadius + 1)^2` 격자를 실제 VNA로 스캔해 최소 점수 포지션 확정.
- **Input 검증 맵 (`BuildInputVerificationMap`)**: `|Γ|` 상한 `[0.02, 0.1, 0.2, 0.4, 0.6, 0.8, 0.9]` 7개 구간 중 `< 0.02`는 전수 포함, 나머지 6개 구간은 32개 각도 섹터(`11.25°`)당 1점씩 선택.

### 4.2 검증 수학 (`Core/Verification/VerificationMath.cs`, `Steps.cs`)

- **기본 변환 (`RfMath`)**: `Γ = (Z - Z0) / (Z + Z0)`, `VSWR = (1 + |Γ|) / (1 - |Γ|)`, `WrapDegrees(θ) = Math.IEEERemainder(θ, 360.0)`, `Mean`은 첫 값 기준 편차 누적으로 부동소수점 반올림 오차 방지.
- **S2 Input Verification**:
  - `GammaError = |Γ_dut - Γ_vna|`
  - `PhaseErrorDeg = wrap(∠Γ_dut - ∠Γ_vna)` (단, `|Γ_vna| < MinGammaForPhase`이면 `null`로 제외)
- **S4 Output Verification**:
  - 정합 타임아웃 포인트는 `Valid = false`로 통계 제외.
  - `GammaError = |Γ_out1 - Γ_calc|`, `PhaseErrorDeg = wrap(Phase_out1 - Phase_calc)`, `PhaseErrorPct = PhaseErrorDeg / 180.0 * 100.0` (잠정), `VoltageErrorPct = (V_out1 / V_calc - 1) × 100`, `CurrentErrorPct = (I_out1 / I_calc - 1) × 100`.
- **S5 Power Linearity Verification (`PowerLinearityStep`, `PowerLinearityRecipe`)**:
  - **이중 상한 적용 (`ResolvePowerLevels`)**: `effectiveMax = min(DutMaxPowerW, BenchRfgMaxPowerW)`. Percent 모드(`[10, 25, 50, 75, 100]`) 또는 ExplicitWatts 모드 지원.
  - 50 Ω 정합 상태에서 각 전력 포인트의 Input/Output 전력 오차(%), Output V/I 오차(%), `Γ` 드리프트, 위상 드리프트 및 선형성 결정계수 `R²`를 산출.

---

## 5. 데이터 저장 · 세션 아카이브 · 보안 설계

### 5.1 결과 폴더 및 설정 경로

- **앱 설정 파일**: `%LocalAppData%\QuantumSensorCal\settings.json` (`SettingsStore`).
- **런타임 진단 로그**: `{AppBaseDir}\runtime_debug.log` (WPF 바인딩 경고/오류, 미처리 예외, 장비 연결/테스트 진단 자동 기록).
- **실행 결과 폴더**: `{ResultsRoot}\YYYY-MM-DD\{Serial}_{HHmmss}\` (덮어쓰기 불가).

| 파일명 | 생성 주체 | 내용 및 보안 구분 |
|---|---|---|
| `{Serial}_{HHmmss}.qscal.json` | `SessionArchiveService.SaveSession` | 전체 실행 스냅샷(`SchemaVersion = "1.0"`, 단계 결과, 백업 계수, Input/Output Cal·Ver, PowerLinearity). 매 단계 종료 시 증분 갱신 |
| `final_calibration_params.json` | `SessionArchiveService.SaveFinalCalibrationParams` | **사내 전용**. `BackupBeforeCalibration`, `InputFinal` / `OutputFinal`(Divisor, Q20, Q20Hex, Physical, Standards) |
| `coefficients_backup.json` | `PrepareStep` | S0 단계에서 읽은 교정 전 Input/Output Q20 8개 계수 |
| `input_cal_raw.xlsx`, `output_cal_raw.xlsx` | `RawLogWorkbook` | A~AI 35열 Raw 워크북 (Python 재계산 호환) |
| `input_coefficients.csv`, `output_coefficients.csv` | `CSharpCalibrationCalculator` | 4행 10열 계수표 (`physical`, `scaled`, `q20`, `q20_hex`) |
| `verification_report.xlsx` | `ExcelRunReportWriter` | `SUMMARY`, `RESULT`, `INPUT`, `OUTPUT` 등 시트 (수식 대신 C# 계산값 직접 기록) |
| `{Serial}_Certificate_{yyyyMMdd_HHmmss}.pdf` | `PdfCertificateWriter` | **고객 제출용**. 외부 라이브러리 없이 순수 PDF 1.4 벡터 스트림으로 생성. **Q20/물리 계수 절대 미포함** (단위 테스트로 강제 검증) |
| `run.json` / `sequence.log` | `RunSummaryWriter` / `RunLog` | 실행 메타데이터 및 텍스트 로그 |

- **NAS 자동 복사 (`TryCopyToNas`)**: `NasRoot`가 비어있지 않으면 `{NasRoot}\YYYY-MM-DD\{Serial}_{HHmmss}\`에 `overwrite: false`로 모든 파일을 복사한다. 예외 발생 시 로컬 저장에 영향을 주지 않고 경고만 기록한다.

---

## 6. 실장비 연동 구현 현황 및 `TODO(USER_INPUT)` 가이드

핵심 진입점: `QuantumSensorCal/src/QuantumSensorCal.Hardware/Real/RealEquipmentAdapters.cs`.

### 6.1 5종 실장비 어댑터 구현 현황

| 어댑터 클래스 | 기반 드라이버 | 구현 완료 기능 |
|---|---|---|
| `Amc600AdvancedDutAdapter` | `AMC600Service` | Ethernet TCP 연결, `PreActivateAsync` → `GetCryptoKeyAsync` → `SetActivateAsync`, 파라미터 목록/값 로드, PIN 기반 `QuantumPlus`/`UnityX` 자동 판별, VVC 이동/조회, Auto/Manual 전환, `IsTunedAsync` 비트 판정(QuantumPlus: `bit0=1 && bit1=0`, UnityX: `bit24=1 && bit26=0`), `ReadSnapshotAsync`(`InputParameterReadAll`, Calculate R/X 폴백 계산 포함), UnityX 내장 RFG (`IRfSource`) |
| `Amc400DdlAdapter` | `AMC400` + `ModbusRtu` | Serial 연결, `Old(0)`/`Latest(1)` FW 타입 분기, `WriteLoadTune` + 허용 오차 `±3` 도달 대기, `ReadLoadActual`/`ReadTuneActual` |
| `Agc7100RfgAdapter` | `AGC7100Service` | Serial 연결, Front/Rear 포트 자동 판별, 최대 안전 출력 상한(`RfgMaxSafePowerW`) 검사, 전력 설정, RF ON/OFF, 모니터 상태 조회 |
| `NetworkAnalyzerVnaAdapter` | `NetworkAnalyzer` | LAN SCPI 연결, Smith Real/Imag 포맷 및 Marker 1 자동 설정, 5회 재시도 포함 `GetMarkerY` |
| `Bird4421APowerSensorAdapter` | `Bird4421A` | Ethernet TCP 5025 연결, Ch 1/2 Forward Power 측정, `10^(attenDb / 10)` 감쇠 보정 적용 |

### 6.2 남은 `TODO(USER_INPUT)` 연동 포인트

실장비 캘리브레이션 투입 전 아래 3개 메서드(`RealEquipmentAdapters.cs`)와 `Steps.cs` S-Param 연동을 확정·구현해야 한다.

| 위치 | 메서드 / 대상 | 필요한 사내 펌웨어·사양 정보 |
|---|---|---|
| `RealEquipmentAdapters.cs:549` | `Amc600AdvancedDutAdapter.SetRawModeAsync` | Input / Output Raw 통계 출력 모드 진입·해제 Advanced 명령 및 파라미터 인덱스 (현재 `NotImplementedException`) |
| `RealEquipmentAdapters.cs:554, 570` | `ReadCoefficientsAsync` / `WriteCoefficientsAsync` | 현재 임시 매핑된 `Open/Short/Load/Gain Re/Im` 8개 인덱스가 실제 펌웨어 2×2 Q20 계수(`Cvv..Cii`) 인덱스·순서·데이터 타입과 일치하는지 최종 확인 |
| `RealEquipmentAdapters.cs:576` | `Amc600AdvancedDutAdapter.CommitCoefficientsAsync` | 비휘발성 메모리(Flash) Commit 명령 및 재부팅 필요 여부·재연결 대기 시간 (현재 `NotImplementedException`) |

### 6.3 v0.2.0.0 주요 기술 업데이트 (2026-12-17)

- **VNA 1-Port OSL Calibration & State (`VnaCalibrationViewModel`, `NetworkAnalyzerVnaAdapter`)**: `E5061B`/`E5080B` Sweep 설정, OPEN/SHORT/LOAD 취득·저장·검증 읽기 및 State(`.sta`/`.csa`) 저장·복원 구현. 연결 시 `Internal / Continuous` 자동 복구 적용.
- **E5061B `SCOMplex(Γ→Z)` 모델별 변환 (`ConvertMarkerReadingToImpedance`)**: E5061B `SCOMplex` 반환값(`Γ`)을 `Z = Z0·(1+Γ)/(1-Γ)`로 변환하고 E5080B `IMP`는 `R, X` 그대로 사용.
- **제품 `<SN>.csv` 자동 매칭 & DDL S-Parameter 지원**: `SParameterResolver`로 시리얼별 `<SN>.csv` 자동 매칭(`AppSettings.SParameterDirectory`), `AppSettings.DdlSParameterFilePath`로 벤치 DDL 10열 CSV 지정 시 S1 초기 DDL 예측(`FindDdlPositionForRfmCenterFromSParams`), S3 Output Cal 최적 분리도 5+ 부하 선정(`SelectOutputCalibrationDdlPositions`), S4 Output Ver 균등 맵 생성(`BuildOutputVerificationDdlMap`) 지원.
- **RFM 중앙(`50%/50%`) 50Ω DDL 자동 정합 & Γ-공간 OSL 2단계 탐색**: `FindDdlPositionForCenterMatchAsync`(Warm-Start Coarse 생략, S1→S2 `ResolvedInputDdlPosition` 공유), Smith Γ-공간 목적함수(`|Γ-1|`, `|Γ+1|`, `|Γ|`), 고속 Fine Search(`0.50% → 0.15%`, 최대 2회) 및 `bigMoveSettleMs ≥ 350ms` + 교차 검증 적용.
- **고속 실시간 폴링 및 UI 안정화**: VNA 전용 60ms 독립 Ethernet 폴링, 벤치 장비 100ms 병렬 폴링(`Task.WhenAll`), Smith Chart `VNA M1` 마커·`OPEN/SHORT/LOAD` 배지·`[OSL 상세 표시]` 토글(`ShowOslSearchDetails`), 2단 헤더 적용. 전체 단위·통합 테스트 **32 / 32 통과**.

---

## 7. 빌드 · 테스트 · 확장 가이드

### 7.1 빌드 및 테스트 명령어

```powershell
# Visual Studio 2022 MSBuild (0 warning / 0 error 확인)
MSBuild.exe QuantumSensorCal/QuantumSensorCal.sln /restore /t:Build /p:Configuration=Debug

# 또는 dotnet CLI 빌드
dotnet build QuantumSensorCal/QuantumSensorCal.sln

# 전체 단위·통합 테스트 실행
dotnet test QuantumSensorCal/QuantumSensorCal.sln --no-build
```

### 7.2 테스트 스위트 구성 (`tests/QuantumSensorCal.Tests/`)

| 테스트 파일 | 주요 검증 항목 |
|---|---|
| `UnitTests.cs` | Γ↔Z 왕복 변환, 부동소수점 비트 정확 평균(`Mean`), 위상 랩핑(`WrapDegrees`), `Wait.UntilAsync` 조건·타임아웃, 검증 통계·CRITERIA 판정, Input 중심부(`|Γ| < MinGammaForPhase`) 위상 제외, 계수 CSV/stdout 파서 |
| `IntegrationTests.cs` | Input/Output Raw 워크북 왕복 후 동일 계수 재현, 시뮬레이션 전체 시퀀스, 취소 시 RF OFF 및 잔여 단계 Skip, 실패 단계 후 RF OFF 보장 |
| `NewFeatureTests.cs` | **Pure C# vs Python Q20 100% 일치성 (Input/Output)**, `ComputeOutputImpedance` 비영(non-zero) VNA Γ 역산, OSL 후보 탐색 및 검증 맵 생성, `DeviceConnectionGate` 단계별 장비 검증, 전체 C# 시퀀스의 세션/파라미터 저장 및 **PDF 내 Q20 계수 미포함 검증**, S5 Power 선형성 이중 상한 및 R²/PDF 종단간 검증 |

### 7.3 신규 모델(레시피) 추가 방법

1. `QuantumSensorCal/src/QuantumSensorCal.App/recipes/` 폴더에 기존 `QuantumPlus_13.56MHz.recipe.json` 또는 `UnityX_40.68MHz.recipe.json`을 복제하거나, 앱의 **레시피 관리** 탭(엔지니어 모드)에서 `+ 추가` / `복제`를 사용한다.
2. `ModelPreset`(`QuantumPlus` 또는 `UnityX`), `FrequencyMHz`, `UseInternalRfGenerator`, `DutMaxPowerW`, `SParameterFilePath`, 단계별 전력·포지션·CRITERIA를 설정하고 저장한다.
3. `AMC600`에 신규 모델용 파라미터 인덱스 프리셋이 필요한 경우 `Drivers/AMC600`의 `ParameterIndexPreset`에 프리셋을 추가하고 `Amc600AdvancedDutAdapter.ConnectAsync`의 모델 판별 로직에 연결한다.

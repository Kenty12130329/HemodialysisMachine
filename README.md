# Hemodialysis Machine (ABZ 2016 Case Study) in VDM++

English　Japanese

## Overview
This repository contains the **VDM++** formal specification (`HemodialysisMachine.vdmpp`) for the **Hemodialysis Machine** case study presented at the **ABZ 2016** conference.

A hemodialysis machine is a safety-critical medical device where software defects can directly endanger a patient's life. This model formally specifies the control software's normal-case behavior, physiological and safety constraints, and fail-safe interlocks using VDM++.

## Model Scale & Features
* **Record Types (5):** `TreatmentParams`, `SensorReading`, `ActuatorState`, `PatientProfile`, `AlarmRecord`
* **Instance Variables (14):** Treatment phase, preparation flags, therapy parameters, sensor readings, actuator states, registered patient profiles, active alarms, and progress counters
* **Safety Invariants (7):** Class invariants (`inv`) corresponding to ABZ 2016 software safety requirements (`R1–R36`), plus a phase domain constraint (`phase <= 9`)
* **Public Operations (18):** Covering Preparation, Initiation/Therapy, Safety/Alarm Handling, and Ending/Reinfusion phases
* **Arithmetic Guards:** Multi-variable preconditions enforcing safe ranges for dialysate temperature (`330–400` in 0.1°C), blood flow (`100–500` mL/min), ultrafiltration volume (`100–4000` mL) and rate (`100–2000` mL/h), bicarbonate (`25–40` mmol/L), therapy time (`60–360` min), arterial/venous pressure, priming volume (`500–1500` mL), and reinfusion volume (`200–400` mL)

## State Machine (Phases `0`–`9`)
| Phase | Name | Description |
| :--- | :--- | :--- |
| `0` | `POWER_OFF` | Machine is powered off |
| `1` | `SELF_TEST` | Waiting for automated self-test |
| `2` | `CONCENTRATE_PREP` | Waiting for dialysate concentrate connection |
| `3` | `TUBING_RINSING` | Waiting for blood tubing attachment and priming |
| `4` | `PARAMS_CONFIG` | Waiting for patient selection and treatment configuration |
| `5` | `PATIENT_CONNECTED` | Patient arterial/venous lines connected; ready to start |
| `6` | `INITIATION_ACTIVE` | Dialysis therapy in progress |
| `7` | `SAFE_STOP_ALARM` | Fail-safe stop triggered by an active alarm |
| `8` | `REINFUSION` | Blood reinfusion phase |
| `9` | `COMPLETED` | Treatment completed and patient disconnected |

## Safety Invariants (`inv`)
1. **INV-1 (Preparation Interlock / R1–R4):** The blood pump cannot run unless self-test, concentrate prep, tubing rinsing, and patient connection are all completed.
2. **INV-2 (Air Detection / SAD R20–R22):** If air is detected, the blood pump must stop and the venous clamp must close.
3. **INV-3 (Blood Leak Detection / BLD R23–R25):** If a blood leak is detected, the UF pump must stop and dialysate bypass must be active.
4. **INV-4 (Temperature Safety / R18–R19):** If the dialysate temperature is outside `33.0–40.0°C` (`330..400`), dialysate bypass must be active.
5. **INV-5 (Heparin Contraindication / R28–R30):** The heparin pump cannot run if heparin is contraindicated for the selected patient.
6. **INV-6 (UF Volume Limit / R33–R36):** Accumulated UF volume must not exceed either the prescribed target or the patient's individual maximum limit.
7. **INV-7 (Critical Alarm Interlock):** If any critical alarm (`severity = 2`) is active, both the blood pump and UF pump must be stopped.

## Public Operations (18)
* **Phase 1 – Preparation:** `PowerOn`, `RunSelfTest`, `ConnectConcentrate`, `RinseAndPrime`, `SelectPatient`, `ConfigureTreatment`
* **Phase 2 – Initiation & Therapy:** `ConnectPatient`, `StartTherapy`, `StepTreatment`, `AdjustBloodFlow`
* **Phase 3 – Safety & Alarm Handling:** `TriggerAirAlarm`, `TriggerBloodLeakAlarm`, `TriggerTempAlarm`, `TriggerPressureAlarm`, `AcknowledgeAndClearAlarm`, `ResumeTherapy`
* **Phase 4 – Ending & Reinfusion:** `StartReinfusion`, `CompleteTreatment`

## Reference
* Atif Mashkoor, *"The Hemodialysis Machine Case Study"*, Proceedings of ABZ 2016, LNCS 9675, Springer, pp. 329–343 (2016).

# 血液透析装置制御システム（ABZ 2016 ケーススタディ）VDM++モデル

## 概要
このリポジトリには、形式手法の国際会議 **ABZ 2016** で提示された**血液透析装置（Hemodialysis Machine）ケーススタディ**の **VDM++** 形式仕様（`HemodialysisMachine.vdmpp`、正常系）が含まれています。

血液透析装置は、ソフトウェアの不具合が患者の生命に直結するセーフティクリティカルな医療機器です。本モデルでは、VDM++を用いて制御ソフトウェアの正常系動作、生理学的・物理的な安全制約、およびフェイルセーフなインターロックを厳密に形式化しています。

## モデル規模・特徴
* **レコード型（5種）：** `TreatmentParams`, `SensorReading`, `ActuatorState`, `PatientProfile`, `AlarmRecord`
* **状態変数（14個）：** 動作フェーズ、準備フラグ、治療パラメータ、センサ計測値、アクチュエータ状態、患者プロファイル集合、発生中アラーム集合、進捗カウンタ 等
* **安全不変条件（7個）：** ABZ 2016 ソフトウェア安全要件（`R1–R36`）に対応するクラス不変条件（`inv`）とフェーズ定義域制約（`phase <= 9`）
* **公開操作（18個）：** 準備 / 開始・治療 / 安全監視・アラーム / 終了・返血の4フェーズ群
* **算術ガード：** 透析液温度（`330..400`, 0.1℃単位）、血流速度（`100..500` mL/min）、限外濾過量（`100..4000` mL）、UF速度（`100..2000` mL/h）、重炭酸塩濃度（`25..40` mmol/L）、治療時間（`60..360` 分）、動静脈圧、プライミング量（`500..1500` mL）、返血量（`200..400` mL）の複合制約

## 動作フェーズ（`0`〜`9`）
| フェーズ | 名称 | 説明 |
| :--- | :--- | :--- |
| `0` | `POWER_OFF` | 電源オフ |
| `1` | `SELF_TEST` | 自己診断待ち |
| `2` | `CONCENTRATE_PREP` | 透析原液接続待ち |
| `3` | `TUBING_RINSING` | 回路装着・プライミング待ち |
| `4` | `PARAMS_CONFIG` | 患者選択・治療パラメータ設定待ち |
| `5` | `PATIENT_CONNECTED` | 患者ライン接続完了・治療開始待ち |
| `6` | `INITIATION_ACTIVE` | 透析治療実行中 |
| `7` | `SAFE_STOP_ALARM` | アラームによる安全停止中 |
| `8` | `REINFUSION` | 返血フェーズ |
| `9` | `COMPLETED` | 治療終了・抜針完了 |

## 安全不変条件（`inv`）
1. **INV-1（準備未完了での血液ポンプ稼働禁止 / R1–R4）：** 自己診断・原液接続・プライミング・患者接続がすべて完了していない限り、血液ポンプは稼働できない。
2. **INV-2（気泡検知時の即時安全停止 / SAD R20–R22）：** 気泡検知時は血液ポンプを停止し、静脈側安全クランプを閉鎖する。
3. **INV-3（漏血検知時のUF停止・バイパス強制 / BLD R23–R25）：** 漏血検知時はUFポンプを停止し、透析液バイパスを有効にする。
4. **INV-4（透析液温度異常時のバイパス強制 / R18–R19）：** 透析液温度が安全域（`330..400`）外の場合は透析液バイパスを有効にする。
5. **INV-5（ヘパリン禁忌患者への投与禁止 / R28–R30）：** ヘパリン禁忌の患者に対してはヘパリンポンプを稼働できない。
6. **INV-6（累積除水量の上限保護 / R33–R36）：** 累積除水量は、目標除水量および当該患者の最大除水量上限を超えない。
7. **INV-7（重大アラーム発生中の全治療ポンプ停止保証）：** 重大アラーム（`severity = 2`）発生中は、血液ポンプおよびUFポンプをともに停止する。

## 公開操作（18個）
* **Phase 1（準備）：** `PowerOn`, `RunSelfTest`, `ConnectConcentrate`, `RinseAndPrime`, `SelectPatient`, `ConfigureTreatment`
* **Phase 2（接続・治療）：** `ConnectPatient`, `StartTherapy`, `StepTreatment`, `AdjustBloodFlow`
* **Phase 3（安全監視・アラーム）：** `TriggerAirAlarm`, `TriggerBloodLeakAlarm`, `TriggerTempAlarm`, `TriggerPressureAlarm`, `AcknowledgeAndClearAlarm`, `ResumeTherapy`
* **Phase 4（終了・返血）：** `StartReinfusion`, `CompleteTreatment`

## 出典・参考文献
* Atif Mashkoor, *"The Hemodialysis Machine Case Study"*, Proceedings of ABZ 2016, LNCS 9675, Springer, pp. 329–343 (2016).

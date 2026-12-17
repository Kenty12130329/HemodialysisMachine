# Hemodialysis Machine (ABZ 2016 Case Study) in VDM++

## Overview
This repository contains a **VDM++** formal specification and model for the **Hemodialysis Machine** case study presented at the **ABZ 2016** conference (5th International Conference on Abstract State Machines, Alloy, B, TLA, VDM, and Z).

A hemodialysis machine is a safety-critical medical device where software defects can directly endanger a patient's life. This model uses VDM++ to formally specify and verify the functional and safety requirements of its control software.

## Modeling Approach (VDM++)
The system is modeled using the object-oriented formal specification language **VDM++** (Vienna Development Method++). Key VDM++ features utilized include:
* **Object-Oriented Architecture:** Physical and logical components of the machine are represented as classes.
* **Invariants & Contracts:** System safety conditions are enforced using class invariants, preconditions (`pre`), and postconditions (`post`).
* **State & Phase Transitions:** The treatment lifecycle and control logic are modeled through explicit state variables and operations.

## System Components
The specification covers the top-level architecture and control of the following primary components:
* **Extracorporeal Blood Circuit (EBC):** Controls the roller pump, tubing, and drip chamber to circulate blood to and from the dialyzer.
* **Safety Air Detector (SAD):** Monitors the return bloodline for air bubbles or the absence of blood before returning blood to the patient.
* **Dialyzer:** Removes waste products and regulates water-soluble substance concentrations in the blood via a semipermeable membrane.
* **Dialysate Supply & Bypass:** Monitors the conductivity and temperature of the dialysate fluid (DF) and diverts it to the drain if it falls outside safe operating ranges.
* **User Interface (UI):** Handles interaction between the machine and the operator.

## Treatment Phases
Starting from `STANDBY`, the dialysis process is structured into three main phases:
1. **Preparation (`PREPARATION`):** Performing automated control function tests, connecting dialysate supplies, and setting rinsing parameters.
2. **Initiation (`INITIATION`):** Connecting the patient's arterial and venous lines, controlling the blood pump, monitoring blood pressure, and detecting faults.
3. **Ending (`ENDING`):** Concluding the therapy, returning blood, and disconnecting the patient.

## Key Safety Requirements
The model focuses on verifying strict safety (`S-x`) and functional (`R-x`) requirements, including:
* **Patient Connection Safety:** The patient must not be connected outside the initiation phase, and arterial/venous connectors must be handled simultaneously (`S-1`, `S-5`).
* **Self-Test Verification:** Automated control function tests must succeed before transitioning to the initiation phase.
* **Blood Flow & Pressure Control:** The requested blood flow rate (BF) must be lowered if the arterial pressure (AP) drops below the safe threshold (`S-8`).
* **Connection Timeout:** A 310-second timeout is enforced from the initial start of the blood pump during patient connection (`R-16`).

## Reference
* **ABZ 2016 Case Study:** Mashkoor, A. (2016). *The Hemodialysis Machine Case Study.* In Proceedings of ABZ 2016.

# 血液透析装置（ABZ 2016 ケーススタディ）VDM++モデル

## 概要
このリポジトリには、形式手法の国際会議 **ABZ 2016**（5th International Conference on Abstract State Machines, Alloy, B, TLA, VDM, and Z）で提示された**血液透析装置（Hemodialysis Machine）ケーススタディ**の **VDM++** による形式仕様およびモデルが含まれています。

血液透析装置は、ソフトウェアの不具合が患者の生命に直結するセーフティクリティカルな医療機器です。本モデルでは、VDM++を用いて制御ソフトウェアの機能要件および安全要件を厳密に形式化・検証しています。

## モデリング手法（VDM++）
本システムは、オブジェクト指向形式仕様記述言語 **VDM++**（Vienna Development Method++）を用いてモデル化しています。主に以下の機能を活用しています。
* **オブジェクト指向アーキテクチャ：** 装置の物理的・論理的コンポーネントをクラスとして表現しています。
* **不変条件と契約（Contracts）：** クラス不変条件（`inv`）、事前条件（`pre`）、事後条件（`post`）を用いてシステムの安全条件を強制しています。
* **状態とフェーズ遷移：** 治療のライフサイクルと制御ロジックを、明示的な状態変数と操作（Operation）によってモデル化しています。

## システムコンポーネント
本仕様は、主に以下の主要コンポーネントのトップレベルアーキテクチャおよび制御を対象としています。
* **体外循環回路（EBC: Extracorporeal Blood Circuit）：** ローラーポンプ、チューブ、ドリップチャンバーを制御し、ダイアライザーとの間で血液を循環させます。
* **安全気泡検知器（SAD: Safety Air Detector）：** 患者の体内に血液を戻す前に、返血回路内の気泡や血液の有無を監視します。
* **ダイアライザー（Dialyzer）：** 半透膜を用いて血液中の老廃物を除去し、水溶性物質の濃度を調整します。
* **透析液供給とバイパス機能（Dialysate Supply & Bypass）：** 透析液（DF）の導電率と温度を監視し、安全範囲から外れた場合は廃液側へ逃がします。
* **ユーザーインターフェース（UI）：** 装置と操作者（医療従事者）間のインタラクションを扱います。

## 治療フェーズ
待機状態（`STANDBY`）から始まり、透析プロセスは以下の3つの主要フェーズで構成されています。
1. **準備（`PREPARATION`）：** 制御機能の自動テスト実行、透析液の接続、リンス（洗浄）パラメータの設定を行います。
2. **開始・治療（`INITIATION`）：** 患者の動脈側・静脈側ラインの接続、血液ポンプの制御、血圧監視、異常検知を行います。
3. **終了（`ENDING`）：** 治療の終了、血液の回収、および患者の切り離しを行います。

## 主な安全要件
本モデルでは、以下のような厳格な安全要件（`S-x`）および機能要件（`R-x`）の検証に焦点を当てています。
* **患者接続の安全性：** 開始フェーズ以外では患者を装置に接続できないこと、また動脈側と静脈側のコネクタを同時に接続すること（`S-1`, `S-5`）。
* **セルフテストの検証：** 開始フェーズへ移行する前に、制御機能の自動テストが必ず成功していること。
* **血流と圧力の制御：** 動脈圧（AP）が安全なしきい値を下回った場合、要求される血流量（BF）を下げること（`S-8`）。
* **接続タイムアウト：** 患者接続中、最初の血液ポンプ起動から310秒のタイムアウトを適用すること（`R-16`）。

## 参考文献
* **ABZ 2016 Case Study:** Mashkoor, A. (2016). *The Hemodialysis Machine Case Study.* In Proceedings of ABZ 2016.

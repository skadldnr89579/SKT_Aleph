# ROOM DEDUCTION 3D — 5-Stage Logic Puzzle
# 방 배치 추리 3D 미스터리
# 部屋配置推理3Dミステリー

---

## 한국어

### 목적
채용 담당자와 평가자, 플레이어에게 별도 설치나 서버 없이 브라우저에서 바로 실행되는 5단계 논리 추리 퍼즐 게임의 규칙, 조작법, 구현 구성을 소개하는 단일 페이지 웹 게임입니다.

### 구성
- 한국어(KR) / English(EN) / 日本語(JP) 실시간 언어 전환
- 5스테이지 진행(스테이지당 제한 시간 4분·다음 판 이동 시 리셋, 허용 실수 5회) 및 매 판 무작위 단서·범인 생성
- 마우스 클릭 및 키보드 조작 지원(방 이동 `WASD`/`방향키`, 용의자 배치 `1~5`, 힌트 `H`, 방 비우기 `Backspace`/`X`, 제출 `Enter`/`Space`, 일시정지 `P`, 재시작 `R`)
- 난이도(판당 4분 / 3분 / 2분) 선택, 효과음(Web Audio API) 및 3D·움직임 효과 줄이기 토글
- `localStorage` 기반 누적 기록·설정 저장 및 손상 데이터 자동 복구·초기화 기능

### 실행
`Stage_02_Browser_Game/index.html`을 최신 브라우저에서 열면 됩니다. 별도 빌드 도구, 서버, 외부 라이브러리가 필요하지 않습니다.

---

## English

### Purpose
A single-page browser logic puzzle game introducing a 5-stage deduction challenge with randomized clues, multilingual support, keyboard/mouse accessibility, and client-side state management without any external dependencies.

### Features
- Real-time Korean (KR) / English (EN) / Japanese (JP) language switcher
- 5-stage progression (4 minutes per stage, timer reset per stage, max 5 mistakes) with dynamically generated unique puzzles
- Full mouse and keyboard controls (move room `WASD`/Arrows, assign suspect `1–5`, hint `H`, clear room `Backspace`/`X`, submit `Enter`/`Space`, pause `P`, restart `R`)
- Stage time limit selector (4m / 3m / 2m), Web Audio sound toggle, and 3D/reduced-motion toggle
- `localStorage` persistence for play records and settings with corrupted-payload recovery and reset tools

### Run locally
Open `Stage_02_Browser_Game/index.html` in a modern browser. No build tools, server, or external libraries are required.

---

## 日本語

### 目的
採用担当者や評価者、プレイヤーに向けて、ビルドツールやサーバーなしでブラウザー上からすぐ遊べる全5ステージの論理推理パズルゲームのルール・操作方法・実装構成を紹介するシングルページWebゲームです。

### 主な機能
- 韓国語(KR) / English(EN) / 日本語(JP) のリアルタイム言語切り替え
- 全5ステージ進行（1ステージ4分・次ステージ移行時にリセット、ミス許容5回）および毎ラウンドのランダム手がかり・犯人生成
- マウスとキーボード操作に対応（部屋移動 `WASD`/矢印キー、容疑者配置 `1〜5`、ヒント `H`、部屋クリア `Backspace`/`X`、提出 `Enter`/`Space`、一時停止 `P`、再スタート `R`）
- 難易度（4分 / 3分 / 2分）切り替え、効果音（Web Audio API）および3D・動き軽減モード切り替え
- `localStorage` による累計記録・設定の保存と破損データ自動復旧・初期化機能

### ローカルでの実行
`Stage_02_Browser_Game/index.html` を最新のブラウザーで開いてください。ビルドツール、サーバー、外部ライブラリは不要です。

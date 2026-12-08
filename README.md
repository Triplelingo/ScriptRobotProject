# 저희 작품 Triplelingo를 소개합니다 🤖
<img width="100%" alt="git_main" src="https://github.com/user-attachments/assets/6a0e28ec-1d8f-40cb-878e-28ee516ae9a8" />

<img width="100%" alt="user_flow_img" src="https://github.com/user-attachments/assets/f003c6a6-df0e-4fa9-a013-e154bebbd757" />


## 한마디로, 영어 대본 연습용 로봇 시스템입니다!
![User Flow](docs/user_flow.svg)

사용자가 웹에 영어 대본을 업로드하면, Raspberry Pi 5 기반 로봇이 상대방 역할을 수행하며 발음 피드백을 제공합니다.

---
# 주요한 3가지 PART!(로봇/웹/AI) 🫸🫷
## 👉 로봇 PART
### Triplelingo 로봇 시연 영상 🤖
<p align="center">
  <a href="https://www.youtube.com/watch?v=AlEG8A28KnE">
    <img src="https://img.youtube.com/vi/AlEG8A28KnE/maxresdefault.jpg" alt="팀 Triplelingo 최종 발표시연영상" width="600" />
  </a>
</p>

---

## 👉 웹 PART 
### 🖥️ 웹 서비스 화면

웹에서 **대본 선택 → 감정 확인 → 역할 선택 → 로봇과 대화 연습 → 결과 리포트 → 연습 기록** 순서로 진행됩니다.

### 1. 로그인 · 회원가입
- 이메일과 비밀번호로 로그인하면 **대본 목록** 화면으로 이동합니다.
- 관리자 계정으로 로그인하면 **관리자 페이지**로 이동합니다.
- 로그인한 뒤에는 상단 메뉴(가이드 · 대본 목록 · 연습 기록 · 설정)와 로그아웃 버튼이 나타납니다.

### 2. 대본 목록 · 업로드
![Upload](docs/upload.jpeg)

- 대본은 카드 형태로 보이며, 카드마다 카테고리, 난이도, 등장인물 수, 대사 수, 분석 상태가 표시됩니다.
- **카테고리 탭**(전체 · 일상회화 · 면접 · OPIc · 영화/드라마)으로 원하는 대본만 골라 볼 수 있습니다.
- **대본 업로드**: 제목, 카테고리, 난이도(초급 · 중급 · 고급)를 정하고 TXT 파일을 올리면 됩니다. 서버가 `인물: 대사` 형식으로 등장인물과 대사를 나누고, 대사마다 감정을 분석해서 저장합니다.
- 카드의 버튼은 **미리보기**(감정 분석 결과 확인), **연습 시작**(역할 선택으로 이동), **삭제**(대사까지 함께 삭제, 복구 불가) 세 가지입니다.

### 3. 대본 미리보기 · 감정 수정
<img width="796" height="494" alt="image" src="https://github.com/user-attachments/assets/6abeccdf-e7e1-43de-83b7-0d7c67eccc03" />

- 등장인물 수, 전체 대사 수, 감정 분류 상태를 요약해서 보여 줍니다.
- 대사를 **인물 · 대사 · 감정** 표로 보여 주고, 인물별로 걸러 볼 수 있습니다.
- AI가 붙인 **감정 태그를 클릭하면** 다른 감정으로 바꿀 수 있고, 바꾼 내용은 DB에 바로 저장됩니다. 이 감정은 로봇의 목소리 스타일과 고갯짓 동작에 반영됩니다.

### 4. 역할 · 목소리 선택
<img width="838" height="430" alt="image" src="https://github.com/user-attachments/assets/d89a1923-8086-42e1-9b35-0327fd5d5db9" />

- 등장인물 중 **내가 연기할 역할**을 고릅니다. 고르지 않은 인물은 로봇이 AI 음성으로 연기합니다.
- 인물마다 **AI 목소리**(여성 · 남성)를 고를 수 있습니다. 목소리를 누르면 그 인물의 첫 대사로 미리듣기가 재생되고, 고른 목소리는 대본별로 기억됩니다.
- 🎧 **그냥 듣기 모드**를 고르면 마이크 없이 모든 대사를 로봇 음성으로 이어서 들을 수 있습니다.

### 5. 로봇과 대화 연습
![Robot](docs/robot.jpeg)

- 대사가 순서대로 진행되며, 화면 위쪽에 지금이 **🤖 AI 상대역 차례**인지 **🎙️ 내 차례**인지 표시됩니다.
- **AI 차례**: 로봇이 감정을 담은 음성으로 대사를 읽습니다. 이때 고갯짓을 하고 LCD 입 모양으로 립싱크합니다.
- **내 차례**: 🎙️ 녹음 시작 → 대사 말하기 → 🛑 녹음 중지 순서로 진행합니다. 녹음하는 동안 로봇 LCD에 발화 파형이 나타납니다. 녹음이 끝나면 바로 발음을 평가하고, **인식된 문장**과 점수를 보여 줍니다.
- 대사마다 **현재 감정**이 함께 표시되어 그 감정을 살려 말하도록 안내합니다.
- 진행률(평가를 마친 내 대사 수), 로봇 연결 상태, 스피커 볼륨 조절을 한 화면에서 확인할 수 있습니다.
- 로봇 연결이 끊기거나 음성 생성에 실패하거나 서버에 연결되지 않으면 경고가 표시됩니다.

### 6. 결과 리포트
<img width="1322" height="626" alt="image" src="https://github.com/user-attachments/assets/ad9db8f1-f7c8-4876-ab6f-f2e92f3e8e0f" />

- 연습을 마치면 **최종 종합 점수**와 함께 영역별 평균 점수를 보여 줍니다.
  - **정확도(Accuracy)**: 단어와 음소를 얼마나 정확하게 발음했는지
  - **유창성(Fluency)**: 리듬과 끊김 없이 자연스럽게 말했는지
  - **발음(Pronunciation)**: 전체 발음 품질을 종합한 점수
- **감정 대사별 AI 피드백**: 대사마다 Ollama가 만든 맞춤 조언을 보여 줍니다.
- **내 녹음 듣기**: 대사마다 내가 녹음한 음성을 다시 들어 볼 수 있습니다.

### 7. 연습 기록
![History](docs/history.jpeg)

- **총 연습 횟수 · 평균 점수 · 최고 점수 · 총 연습 대사 수**를 통계 카드로 보여 줍니다.
- 세션 히스토리에서 연습마다 대본, 역할, 점수, 영역별 점수를 확인할 수 있습니다.
- **상세 보기**를 누르면 그때의 결과 리포트를 다시 볼 수 있습니다.

### 8. 설정
- **프로필**: 이름과 닉네임을 수정합니다.
- **음성 설정**: 로봇이 말하는 속도(TTS 속도)와 녹음할 때의 **마이크 감도**(낮음 · 보통 · 높음)를 바꿀 수 있습니다. 마이크 감도에 따라 자동 음량 조절과 잡음 제거 설정이 달라집니다.
- **계정**: 로그아웃합니다.

### 9. 사용 가이드
- 대본 선택부터 결과 리포트까지 **5단계 흐름**을 마우스 클릭 시뮬레이션으로 보여 줍니다. 처음 쓰는 사람도 따라 하며 사용법을 익힐 수 있습니다.

### 10. 관리자 페이지
- 전체 회원 수, 정상 회원 수, 차단 회원 수를 보여 줍니다.
- 이름, 닉네임, 이메일로 회원을 검색하고 정보를 수정하거나, 회원을 차단 · 복구 · 삭제할 수 있습니다.

---

## 👉 AI PART 
### 🤖 AI 파이프라인: 점수는 클라우드, 코칭은 로컬

![Azure](https://img.shields.io/badge/Azure_Speech-0078D4?logo=microsoftazure&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white)
![Mistral](https://img.shields.io/badge/Mistral_7B-FF7000?logo=mistralai&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![DistilRoBERTa](https://img.shields.io/badge/DistilRoBERTa-FFD21E?logo=huggingface&logoColor=black)

Triplelingo는 **정량적 음성 분석·합성(Azure Speech SDK)** 과 **정성적 언어 피드백 생성(Ollama · Mistral)** 을 연계한 **하이브리드 AI 파이프라인**으로 동작합니다.

> 📊 **Azure**는 "얼마나 틀렸는지"를 측정하고, 🦙 **Ollama**는 "왜 틀렸고 어떻게 고칠지"를 설명합니다.

![AI Pipeline](docs/ai_pipeline3.svg)

### 1. 전체 동작 흐름 (Azure ↔ Ollama 연계)

1. **🔄 음성 전처리 (WebM → PCM WAV)**<br>
   브라우저에서 녹음된 음성을 FastAPI 서버에서 메모리(`io.BytesIO`) 기반으로 16kHz Mono 16-bit PCM WAV로 변환해, 디스크 입출력 지연을 줄입니다.

2. **☁️ 발음 정밀 평가 (Azure Pronunciation Assessment)**<br>
   대본 기준 문장(Reference Text)과 사용자 음성을 비교해 **정확도(Accuracy) · 유창성(Fluency) · 완성도(Completeness) · 발음 종합(Pronunciation)** 점수를 산출하고, 단어별 상태(정상 / 발음 오류 / 누락)를 추출합니다.


3. **🦙 조건부 로컬 LLM 피드백 (Azure 점수 → Ollama)**
   - **80점 이상**: 즉시 칭찬 피드백을 반환해 불필요한 지연을 줄입니다.
   - **80점 미만**: Azure 분석 결과(원문 문장, 실제 인식된 발화, 오류·누락 단어)를 프롬프트로 구성해 로컬 **Ollama(Mistral)** 에 전달하고, 누락 단어 · 발음 유의점 · 억양·흐름 개선 사항을 **1~2문장의 맞춤형 코칭**으로 생성합니다.
   - Ollama가 꺼져 있으면 **고정 문구 피드백으로 자동 대체**되어 연습이 끊기지 않습니다.


4. **🎭 감정 반영 음성 합성 (Azure Neural TTS + SSML)**<br>
   대사의 감정 태그(`joy`, `sadness`, `anger`, `fear` 등)에 맞춰 SSML(`mstts:express-as`, 발화 속도·음높이 조절)을 생성해 감정이 실린 AI 상대역 음성을 출력합니다. 감정 태그는 DistilRoBERTa가 앞 3줄 문맥을 반영해 분류합니다.

### 2. 피드백 예시

| 항목 | 내용 |
|------|------|
| 📄 원문 | `I would like to book a table for two.` |
| 🎙️ 인식된 발화 | `I like to book table for two.` |
| ☁️ Azure 결과 | 정확도 72 · 유창성 78 · 누락 단어: `would`, `a` |
| 🦙 Ollama 피드백 | "would와 a가 빠졌어요. 'would like'를 한 덩어리로 부드럽게 이어서 말해 보세요." |

> ⚠️ 위 값은 예시입니다.

### 3. 점수는 이렇게 계산돼요

종합 점수는 **정확도 · 유창성 · 발음 세 점수의 평균**입니다.

```
종합    92
정확도  89  ████████▉░
유창성  96  █████████▋░
발음    90  █████████░░
```

실제 코칭 예시 (대사 3 · `fear`):

> 💬 "The only minor issue is the word **Wait**, emphasize the /w/ onset for clearer delivery."

### 4. 왜 Azure와 Ollama를 함께 썼을까?

| | ☁️ Azure Speech SDK | 🦙 Ollama (Mistral) |
|---|---|---|
| **입력** | 🎙️ 음성 | 📝 텍스트 |
| **환경** | Cloud | Local (`localhost:11434`) |
| **역할** | 음소·단어 단위 발음 평가, 감정 스타일 TTS | 점수로는 알 수 없는 구체적 교정 설명 |
| **강점** | 정확도가 중요한 부분 | 비용 $0 · 텍스트 외부 전송 없음 |


---

## 주요 기능
 
| 기능 | 설명 |
|------|------|
| 📄 대본 업로드 & 파싱 | TXT 대본 업로드(카테고리·난이도 지정) → `인물: 대사` 형식으로 등장인물·대사 자동 분리 후 DB 저장, 대본 삭제 |
| 🧠 감정 분류 | DistilRoBERTa 기반 7감정 분류(앞 3줄 문맥 반영) → 서보 동작 패턴 자동 매핑 |
| ✏️ 감정 수정 | 미리보기 화면에서 대사별 감정 수정 → DB에 즉시 저장 |
| 🔊 TTS 음성 생성 | Azure Neural TTS + SSML 감정 스타일 적용 (Andrew / Ava Neural) |
| 🤖 로봇 제어 | WebSocket으로 RPi5에 오디오 + 감정 + viseme 전송 → 서보 고갯짓 + I2S 재생 + LCD 립싱크 |
| 🎧 그냥 듣기 모드 | 녹음·평가 없이 모든 대사를 로봇 음성으로 연속 청취 |
| 🎙️ 발음 평가 | Azure Pronunciation Assessment → 정확도·유창성·완성도 점수 + 단어별 피드백 (80점 미만 시 Ollama 맞춤 피드백) |
| 🔈 로봇 상태·볼륨 | 연습 화면에서 로봇 연결 상태 표시, 스피커 볼륨 조절 |
| 📊 연습 기록 | 연습 결과 저장 및 히스토리·상세 조회 |
| 🧭 사용 가이드 | 대본 선택부터 결과 리포트까지 5단계 흐름을 클릭 시뮬레이션으로 안내 |


---

## 시스템 구성

```
Triplelingo/
├── frontend/     ← React 프론트엔드 (Vite)
├── server/       ← FastAPI 백엔드 (main.py, ws_router.py, database.py)
├── hardware/     ← Raspberry Pi 5 제어 코드 (ws_client.py, servo_controller.py, lcd_mouth.py)
├── database/     ← MySQL 스키마·샘플 데이터·마이그레이션
└── docs/         ← 문서·다이어그램
```

---

## 기술 스택

| 구분 | 기술 |
|------|------|
| 프론트엔드 | React (Vite), JavaScript |
| 백엔드 | FastAPI (Python 3.11), SQLAlchemy |
| 하드웨어 | Raspberry Pi 5, PCA9685, MG996R 서보 × 3, MAX98357A I2S, 3.5인치 TFT LCD |
| AI/ML | Azure TTS/STT, Azure Pronunciation Assessment, DistilRoBERTa 감정 분류, Ollama(mistral) 피드백 |
| DB | MySQL 8.0 |
| 통신 | WebSocket (RPi5 ↔ 서버), REST API (프론트 ↔ 서버) |

---

## 실행 방법

### 0. 사전 준비

| 프로그램 | 용도 | 필수 여부 |
|----------|------|----------|
| MySQL Server 8.0 | DB (윈도우 서비스로 실행 중이어야 함) | 필수 |
| Python 3.11 | 백엔드 | 필수 |
| Node.js (LTS) | 프론트엔드 | 필수 |
| ffmpeg (PATH 등록) | 녹음 파일(webm) 변환 — 없으면 발음 평가 실패 | 필수 |
| Ollama + `mistral` | 80점 미만 시 맞춤 피드백 (꺼져 있으면 고정 문구로 대체) | 선택 |

### 1. 데이터베이스

MySQL Workbench에서 SQL 파일을 열고 전체 실행(⚡)합니다. UPDATE 문이 있으므로 **Safe Updates를 끈 상태**(`SET SQL_SAFE_UPDATES = 0;`)에서 실행합니다.

| 상황 | 실행 순서 |
|------|----------|
| 새로 설치 | `triplelingo_schema_latest.sql` → `triplelingo_sample_data.sql` (1회만) |
| 기존 DB 업데이트 | (백업 후) `triplelingo_schema_latest.sql` → `migrate_20261103_web_merge.sql` |

`server/database.py`의 접속 비밀번호를 본인 MySQL root 비밀번호로 맞춥니다.
```python
DATABASE_URL = "mysql+pymysql://root:<비밀번호>@127.0.0.1:3306/triplelingodb"
```

### 2. 백엔드 서버

```bash
cd server
python -m venv .venv
.venv\Scripts\activate           # macOS/Linux: source .venv/bin/activate
pip install fastapi uvicorn websockets python-dotenv python-multipart sqlalchemy pymysql requests azure-cognitiveservices-speech pydub numpy transformers torch
```

`server/.env` 파일 생성:
```
AZURE_SPEECH_KEY=your_key
AZURE_SPEECH_REGION=your_region
```

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

> `--host 0.0.0.0`이 없으면 RPi5가 서버에 접속할 수 없습니다. 첫 실행 시 윈도우 방화벽에서 **개인 네트워크 허용**을 선택합니다.  
> 대본을 처음 열 때 감정 분석 모델을 내려받느라 수십 초 걸릴 수 있습니다.

### 3. 프론트엔드

```bash
cd frontend
npm install
npm run dev
```

브라우저(Chrome)에서 `http://localhost:5173` 접속 — 테스트 계정 `hong@example.com` / `12345678`

### 4. RPi5 하드웨어 클라이언트

노트북과 RPi5를 같은 네트워크에 연결한 뒤, 노트북 IP(`ipconfig`의 IPv4 주소)를 확인합니다.

```bash
source ~/robot/.venv/bin/activate
cd ~/robot
python -u ws_client.py                                 # 기본 서버 주소 사용
SERVER_HOST=192.168.137.1 python -u ws_client.py       # 서버 주소 지정 (예: 노트북 핫스팟)
```

> 서버가 먼저 실행된 상태여야 WebSocket 연결이 됩니다.  
> 기본 연결 주소: `ws://192.168.0.102:8000/ws/robot` (`SERVER_HOST`, `SERVER_PORT` 환경변수로 변경)

### 실행 순서 요약

```
MySQL 확인 → (Ollama) → 백엔드 서버 → 프론트엔드 → RPi5 클라이언트 → 브라우저 접속
```

---

## 시스템 흐름 및 담당 역할

![Architecture](docs/architecture.svg)

---

## API 엔드포인트

### 인증·사용자
| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/register` | 회원가입 |
| POST | `/login` | 로그인 |
| PUT | `/api/users/profile` | 프로필 수정 |
| GET | `/users` | 사용자 목록 (관리자) |
| PATCH | `/users/{id}` · `/users/{id}/status` | 사용자 정보·상태 수정 (관리자) |
| DELETE | `/users/{id}` | 사용자 삭제 (관리자) |

### 대본
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/scripts` | 대본 목록 (카테고리·난이도 포함) |
| POST | `/scripts/upload` | TXT 대본 업로드 → 파싱·감정 분류 후 저장 |
| DELETE | `/scripts/{id}` | 대본 삭제 (대사 함께 삭제) |
| GET | `/api/scripts/{id}` | 대본 상세 (대사·감정, 대사가 없으면 자동 분석) |
| PATCH | `/api/scripts/{id}/lines/{line_id}/emotion` | 대사 감정 수정 |
| GET | `/api/scripts` | 전체 대본 목록 (구버전) |
| POST | `/scripts` | 대본 저장 (구버전) |
| POST / GET | `/api/scripts/{id}/lines` | 대사 라인 저장·조회 |
| PATCH | `/api/lines/{id}/emotion` | 감정 수정 (구버전) |

### 로봇 제어
| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/api/robot/speak` | TTS·viseme 생성 후 RPi5 전송, 재생 시간 반환 |
| POST | `/api/robot/standby` | 사용자 차례 전환 (LCD 발화 파형 시작) |
| POST | `/api/robot/end_recording` | 녹음 종료 신호 전송 |
| GET | `/api/robot/status` | RPi5 연결 여부 |
| GET / POST | `/api/robot/volume` | 로봇 스피커 볼륨 조회·변경 |
| WS | `/ws/robot` | RPi5 WebSocket 연결 |

### 발음 평가
| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/api/evaluate` | 음성 파일 업로드 → 발음 점수·피드백 반환 |
| POST | `/api/speak` | 브라우저 TTS 재생 (테스트용) |

### 연습 기록
| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/practice-results` | 연습 결과 저장 |
| GET | `/practice-results/{user_id}` | 사용자 연습 기록 조회 |
| GET | `/practice-results/detail/{result_id}` | 연습 상세 조회 |
| POST / GET | `/api/sessions` · `/api/sessions/{user_id}` | 연습 세션 (현재 미사용) |

---

## 하드웨어 구성

| 부품 | 인터페이스 | 역할 |
|------|-----------|------|
| Raspberry Pi 5 | — | 중앙 컨트롤러 |
| PCA9685 | I²C (0x40) | 서보 PWM 드라이버 |
| MG996R × 3 | PWM | TILT / ROLL / PAN 3축 |
| MAX98357A | I2S | TTS 음성 출력 |
| 3.5인치 TFT LCD | SPI | 입 모양 립싱크(viseme), 사용자 발화 파형 표시 |
| USB 마이크 | USB 3.0 | 음성 입력 |

---

## 팀

| 이름 | 담당 | 개인 깃 주소 |
|------|------|-------------|
| 장혜미 (팀장) | 하드웨어 제어, WebSocket 통신, RPi5 클라이언트 | https://github.com/jang-hyemi |
| 윤설희 | 감정 분류, 대본 파싱, MySQL DB 설계 |  https://github.com/tjfgml12 |
| 비다 | TTS/STT/발음 평가, React 프론트엔드 | https://github.com/vida2398 |

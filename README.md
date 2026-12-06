# 저희 작품 Triplelingo를 소개합니다 🤖
<img width="100%" alt="git_main" src="https://github.com/user-attachments/assets/6a0e28ec-1d8f-40cb-878e-28ee516ae9a8" />

<img width="100%" alt="user_flow_img" src="https://github.com/user-attachments/assets/f003c6a6-df0e-4fa9-a013-e154bebbd757" />


## 한마디로, 영어 대본 연습용 로봇 시스템입니다!
![User Flow](docs/user_flow.svg)

사용자가 웹에 영어 대본을 업로드하면, Raspberry Pi 5 기반 로봇이 상대방 역할을 수행하며 발음 피드백을 제공합니다.

---
# Triplelingo 로봇 시연 영상 🤖
<p align="center">
  <a href="https://www.youtube.com/watch?v=AlEG8A28KnE">
    <img src="https://img.youtube.com/vi/AlEG8A28KnE/maxresdefault.jpg" alt="팀 Triplelingo 최종 발표시연영상" width="600" />
  </a>
</p>

---

## Triplelingo를 통해 할 수 있는 것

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
- 등장인물 수, 전체 대사 수, 감정 분류 상태를 요약해서 보여 줍니다.
-

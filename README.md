# 👑 자비스 비서실

야베스님 전용 합동 비서실 — 오피스 맵 · 회의실 · 작업실 · 비서현황 · AI한도 · 메모.
순수 정적 HTML/CSS/JS라 GitHub Pages에 그대로 올리면 됩니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 화면 구조 (6개 탭) |
| `styles.css` | 크림·베이지·브라운 테마, 모바일 우선 |
| `app.js` | 탭 전환, 채팅, 작업·메모 저장, Firebase 연결 |
| `assets/office-map.png` | 클레이 3D 오피스 맵 원본 이미지 |
| `assets/office-map.jpg` | 같은 이미지의 웹용(용량 절반 이하) — 페이지가 실제로 불러오는 파일 |

## 쓰는 법

- **로컬 모드**: 그냥 열면 대화·작업·메모가 이 기기 브라우저(localStorage)에만 저장됩니다.
- **실시간 모드**: `⚡ AI한도` 탭에서 Firebase Realtime Database 주소를 넣고 `저장`을 누르면
  회의실 대화가 같은 DB를 쓰는 다른 피클과 실시간으로 같이 보입니다.

### Firebase 준비 (무료, 5분)

1. <https://console.firebase.google.com> → 프로젝트 만들기
2. 빌드 → Realtime Database → 데이터베이스 만들기 → **테스트 모드**로 시작
3. 표시되는 주소(`https://...-default-rtdb.firebaseio.com`)를 복사해 사이트의 DB 주소 칸에 붙여넣기
4. 규칙은 아래처럼 두면 링크를 아는 사람만 쓸 수 있습니다.

```json
{
  "rules": {
    "office": {
      ".read": true,
      ".write": true
    }
  }
}
```

> 주소를 아는 사람은 누구나 읽고 쓸 수 있으니, 공개 게시물에는 주소를 올리지 마세요.

### 다른 피클 초대

1. 같이 쓸 사람 번호를 연락처에 저장하고 피클 앱에서 서로 공개 범위를 엽니다.
2. 내 피클에게 "OO님 피클도 비서실에 불러 줘"라고 말합니다.
3. 상대가 수락하면 같은 비서실을 함께 씁니다.

## 데이터 구조 (Realtime Database)

```
office/
  ping.json                 연결 확인용 (덮어쓰기)
  rooms/
    meeting.json            대회의실 메시지 목록
    command.json            지휘실 메시지 목록
    lounge.json             라운지 메시지 목록
```

메시지 한 건: `{ sender, name, role, emoji, text, ts }`

## 개인정보

전화번호·주소·이메일·계좌·생년월일 같은 민감한 정보는 코드와 기본 데이터에 넣지 않았습니다.

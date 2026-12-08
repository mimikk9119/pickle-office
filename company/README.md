# 회사 합동 비서실 🏢

케이민그룹 · 내추럴가든 · 오클리앙의 회사 업무 전용 합동 비서실입니다.
개인용 비서실(`../index.html`, 주소 `https://mimikk9119.github.io/pickle-office/`)과 **파일·데이터·입장 코드·로컬 저장소가 모두 분리**되어 있습니다.

- 주소: <https://mimikk9119.github.io/pickle-office/company/>

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 화면 전체 (잠금 화면 + 4개 탭) |
| `styles.css` | 개인 비서실과 같은 크림·베이지 톤 디자인 |
| `app.js` | 잠금(코드), 회의실·작업실·비서현황·메모, Firebase 실시간 동기화 |

## 회의실

| 회의실 | 용도 |
| --- | --- |
| 🏢 전체 공지 | 회사 전체가 함께 보는 방 (기본) |
| 🌸 오클리앙 | 오클리앙(O'Clearien) 업무 |
| 🌿 내추럴가든 | 내추럴가든(NATURAL GARDEN, INC) 업무 |
| 🇰🇷 케이민그룹 | 케이민그룹(주)·비케이엠 업무 |

## 기본 멤버

`👑 대표님 (대표)`, `👩‍💼 팀장님 (팀장)`, `🟦 바부탱 (메인 비서)`, `🤖 팀장님 피클 (서브 비서)`
회의실 하단 **+ 멤버 추가** 로 직원·다른 비서를 추가할 수 있습니다.

## 입장 코드

- 회사 전용 입장 코드는 **비서실 관리자가 따로 전달합니다.** 이 문서와 소스에는 적지 않습니다.
- 입력한 코드는 파일에 평문으로 남지 않고, 솔트(`company-verify-v1:`)를 붙인 **SHA-256 해시로만 비교**합니다 (`app.js`의 `DEFAULT_CODE_HASH`).
- 우측 상단 **⚙ → 🔑 입장 코드 변경** 으로 바꿀 수 있습니다. 바꾼 코드는 그 기기의 `localStorage`에 해시로만 저장됩니다.
- 한 번 입장한 기기는 세션 해시가 남아 다시 열 때 코드를 묻지 않습니다. **⚙ → 🔒 잠금** 은 즉시 잠그고 실시간 연결도 끊습니다.

## 데이터 분리

- 브라우저 저장소 키 접두사: `companyOffice.*.v1` (개인 비서실은 `pickleOffice.*.v2`) → 같은 브라우저에서 두 앱을 써도 데이터가 섞이지 않습니다.
- 실시간 DB 경로: `rooms/{roomKey}/office/...` — `roomKey = sha256("company-room-v1:" + 회사 입장 코드)`.
  개인 비서실은 다른 솔트(`pickle-room-v2:`)와 다른 코드를 쓰므로 **DB 방 경로 자체가 다릅니다.** 개인 방의 데이터는 읽지도 쓰지도 않습니다.
- 실시간 DB는 개인 비서실과 같은 Firebase 프로젝트(`pickle-office-a97e9`)를 쓰며, 규칙은 루트 읽기/쓰기를 막고 `rooms/$roomKey`만 허용하는 기존 규칙 그대로입니다.

## 배포

`main`·`gh-pages` 두 브랜치에 함께 올리면 GitHub Pages에 반영됩니다.

```bash
git add -A && git commit -m "회사 전용 합동 비서실(company/) 추가"
git push origin main && git push origin main:gh-pages
```

`app.js`·`styles.css`를 고칠 때는 `index.html`의 `?v=` 숫자를 올려 캐시된 옛 화면이 남지 않게 합니다(현재 `?v=1`).

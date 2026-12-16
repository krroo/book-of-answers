# 답변의 책

마음속으로 질문을 떠올리고 책장을 쓸어 넘기면, 손을 뗀 쪽에 한국어 답이 나오는 웹앱입니다.
서버 없이 정적 파일만으로 동작하고 홈 화면에 설치(PWA)할 수 있습니다.

## 설치 (홈 화면에 추가)

| 기기 | 방법 |
|---|---|
| iPhone/iPad | Safari에서 주소 열기 → 공유 버튼 → **홈 화면에 추가** |
| Android | Chrome 메뉴 → **앱 설치** (또는 홈 화면에 추가) |

설치한 뒤 한 번 온라인으로 열어 두면 이후엔 오프라인에서도 열립니다.

## 구성

- `index.html` : 앱 전체 (책 열기, 쓸어 넘기기, 소리)
- `answers.js` : 답변 303개 (여기만 고치면 문구를 바꾸거나 늘릴 수 있음)
- `sfx/` : 책장 넘기는 소리 10개 (CC0, [10 book page flips](https://opengameart.org/content/10-book-page-flips) by StarNinjas)
- `manifest.webmanifest`, `sw.js`, `icons/` : 홈 화면 설치와 오프라인용

## 배포 (GitHub Pages)

저장소 Settings → Pages → Branch `main` / `(root)`.
앱 코드나 `answers.js`를 고치면 `sw.js`의 `CACHE` 이름(`book-of-answers-v2`)의 숫자를 올려 주세요. 안 올리면 이미 설치한 기기에 새 버전이 늦게 반영될 수 있습니다.

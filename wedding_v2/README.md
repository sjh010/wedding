# wedding_v2 — Tape Card 리뉴얼

Page Sisters [테이프 카드](https://www.pagesisters.cc/designs/tape-card) 레퍼런스와 첨부 스크린샷을 기준으로 전면 재작성한 버전입니다. 루트 `index.html`과 분리되어 있습니다.

## 실행

```sh
cd /Users/jeonghwanso/workspace/wedding
python3 -m http.server 8000
```

- 로컬: `http://localhost:8000/wedding_v2/`  
- **배포:** [https://sjh010.github.io/wedding/wedding_v2/](https://sjh010.github.io/wedding/wedding_v2/)

디자인·여백 조정: `index.html` 상단 CSS `:root` (`--gray-section`, `--sect-gap` 등).

GitHub Pages에 메인으로 쓰려면 배포 전 `../assets/` 경로를 `assets/`로 바꾸거나, 루트 `index.html`을 이 파일로 교체하면 됩니다.

## 문서

- `DESIGN.md` — 색·타이포·섹션 원칙

## 데이터

`index.html` 하단 `CONFIG` — 기존 예식 정보·연락처·갤러리와 동일합니다.

## 카카오맵(JavaScript) 연동

오시는 길 섹션 지도는 **카카오맵 JavaScript SDK**만 사용합니다(백엔드·서버 비밀 키 불필요). 카카오톡 공유용 `kakaoJsKey`와는 별도입니다.

1. [Kakao Developers](https://developers.kakao.com) → **내 애플리케이션** → 앱 선택 → **JavaScript 키** 복사.
2. 왼쪽 메뉴 **카카오맵** → **[사용 설정]**(활성화) **ON**. (예전 「제품 설정」이 **카카오맵** 단독 메뉴로 바뀐 UI가 많습니다.) 꺼져 있으면 지도 SDK가 거절됩니다.
3. **[앱 설정] → [플랫폼] → Web** → JavaScript 키에 사이트 도메인 등록 (`http://localhost:8000`, GitHub Pages URL 등. 주소창과 동일하게).
4. `CONFIG.kakaoMapJsKey`에 키 입력.

### 유료 API 메뉴만 보일 때

**[유료 API]**에 카카오맵이 있는 것은 정상입니다. 지도 API가 무료 쿼터 + 초과 시 유료 구조이기 때문입니다.

- **이 계정에서 처음 카카오맵을 켜는 앱**(일반 청첩장): 위 **2번 사용 설정 ON** + 도메인만으로 시작. 비즈월렛·유료 API **사용 중**은 보통 필요 없습니다.
- **다른 앱에서 이미 카카오맵을 켠 적**이 있으면 이 앱은 무료 쿼터 대상이 아닐 수 있어, [유료 API] 비즈월렛 연결·카카오맵 유료 사용이 필요할 수 있습니다.

문서: [카카오맵 이해하기](https://developers.kakao.com/docs/latest/ko/kakaomap/common) · [유료 API](https://developers.kakao.com/docs/latest/ko/app-setting/paid-api)

예식장 좌표는 `CONFIG.venue.coords`에 고정되어 있습니다. `file://`이 아닌 localhost 또는 HTTPS에서 테스트하세요.
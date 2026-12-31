# wedding_v2 디자인 시스템

레퍼런스: [PageSisters Tape Card](https://www.pagesisters.cc/designs/tape-card)

## White & Gray 팔레트

| 토큰 | 값 |
| --- | --- |
| `--white` | `#FFFFFF` |
| `--gray-section` | `#EEEEEE` (섹션 회색 — 여기만 바꿔 톤 조정) |
| 본문 | `#222222` |
| 보조 | `#707070` |
| 테두리 | `#CCCCCC` |

섹션 배경: Cover·Day·Location·Account 흰색 / Invitation·Gallery·RSVP·Closing(공유·링크 포함) 회색.

표지 테이프·흑백 사진 유지. 갤러리·지도 사진은 컬러.

### 여백 (CSS `:root`)

| 변수 | 역할 |
| --- | --- |
| `--px` | 좌우 여백 |
| `--sect-y` | 섹션 안쪽 위·아래 |
| `--sect-gap` | 섹션 사이 |
| `--sect-bridge` | 표지↔Invitation 등 색 전환 구간 |

## 공통

| 항목 | 값 |
| --- | --- |
| 콘텐츠 너비 | 334px (좌우 28px) |
| 섹션 간격 | `--sect-gap` (기본 88px) |
| 영문 | Cormorant Garamond |
| 한글 | Noto Serif KR / Noto Sans KR |

종이 질감은 `grain.png`를 낮은 투명도로만 적용합니다.

## 원칙

- 카드·그림자·둥근 UI 없이 한 장의 종이 위에 타이포와 사진을 배치합니다.
- 테이프는 표지 사진 상단 한 줄만 사용합니다.
- 스크롤 진행바, 오프닝 모달, 패럴랙스, 키네틱 텍스트 없음.

## 섹션

1. Cover — save the date / 사진 / 날짜 / 이름  
2. Invitation — INVITATION + 인사 + 혼주  
3. Wedding Day — 일시 + 달력 + D-Day  
4. Gallery — 2열 에디토리얼 그리드  
5. Location — 장소 + 지도(선택) + 교통  
6. RSVP / Account — 절제된 버튼  
7. Closing — 전면 사진 + 감사 인사 + 공유  
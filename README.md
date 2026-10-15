# 03-pjt : 반응형 웹 페이지 구성

> AI 기반 도서 분석과 창작 지원 통합 솔루션 서비스 **ThRead** 의 메인 페이지 / 도서 상세 페이지를
> HTML, CSS, Bootstrap 5.3 으로 반응형 구현

## 1. 프로젝트 구조

```
03-pjt/
├── 01-navbar.html             # F301, F302  Navbar & Hero
├── 02-bestseller.html         # F303        베스트셀러 (Carousel)
├── 03-ai_recommendation.html  # F304        AI 추천 (Grid System)
├── 04-genre_list.html         # F305        장르별 도서 목록 (Flexbox)
├── 04-genre_list_grid.html    # F310 (심화) 장르별 도서 목록 (CSS Grid)
├── 05-popular_thread.html     # F306        인기 쓰레드 (Card + Pagination)
├── 06-main.html               # F307, F308, F309  메인 페이지 결합 + 로그아웃 Modal + 베스트셀러 오버랩
├── 07-book_detail.html        # F311 (심화) 도서 상세 페이지 - 채식주의자
├── assets/                    # 이미지, 폰트
└── screenshots/               # 실행 화면 캡쳐 (desktop 1280px / mobile 390px)
```

실행: 브라우저로 `06-main.html` 을 열고, 베스트셀러의 **채식주의자** 를 클릭하면 상세 페이지로 이동합니다.

## 2. 요구사항별 구현 내용

### F301, F302 - Navbar & Hero
- `navbar-expand-sm` 으로 576px 미만에서 토글(햄버거) 메뉴로 전환, `data-bs-theme="dark"` 로 토글 아이콘을 흰색 처리
- Navbar 는 `position: absolute; top: 0; z-index: 1000;` 으로 Hero 위에 고정, 배경 투명
- 로고 `Th`(#fff) / `Read`(#fe4a51) 를 `<span>` 으로 분리해 색상 지정, GmarketSansTTFMedium 적용
- 메뉴는 SBAggro_L 폰트, 기본 흰색 → hover 시 #fe4a51
- Hero 제목은 `<br class="d-sm-none">` 으로 576px 미만에서만 "AI 기반 도서 분석 및" 뒤에서 줄바꿈

### F303 - Bestseller
- 좌측 제목과 우측 Carousel(폭 696px = 도서 4권 + 사이 간격 24px)을 `d-flex justify-content-center` 로 묶어 중앙 정렬, 모바일에서는 `flex-column` 으로 세로 배치
- Next 버튼은 지름 50px 원형으로 마지막 도서 이미지의 오른쪽 가장자리에 걸치도록 배치
- 12권을 4권씩 3개의 `carousel-item` 으로 구성, `data-bs-ride="carousel"` 로 자동 전환
- `carousel-control-prev` 는 작성하지 않고 Next 버튼만 출력 (붉은 원형 버튼으로 커스텀)
- 이미지 `width: 150px; height: 220px; object-fit: cover;` 고정, `text-center` 로 중앙 정렬

### F304 - AI Recommendation
- 섹션 폭 80% + `margin: 0 auto` 로 중앙 정렬
- `col-md-7` : `col-md-5` (7:5) 그리드, `align-items-center` 로 두 영역 수직 중앙 정렬
- "활동 데이터 기반" 을 `<span class="highlight">` 로 감싸 #fe4a51 / SBAggroOTF_L / 1.3rem 적용

### F305 - Genre List (Flexbox)
- `display: flex; flex-wrap: wrap; gap` 컨테이너
- 아이템 `flex: 0 0 calc((100% - 3 * gap) / 4)` → 4열, `aspect-ratio: 1/1` 로 고정 크기 유지
- 이미지는 `width/height: 100%; object-fit: cover` 로 부모 크기에 맞춰 채움
- 장르명은 `position-absolute bottom-0 start-0` 으로 좌측 하단 오버레이
- 576px 미만: `flex: 0 0 100%` → 1열

### F306 - Popular Thread
- `row row-cols-1 row-cols-sm-3` : 576px 미만 1열(100%), 이상 3열
- `card h-100` 이 flex column 이므로 `card-footer` 가 항상 카드 아래에 고정됨
- 카드 이미지 `height: 200px; object-fit: cover` 로 높이 고정, 도서명 #fe4a51
- Pagination 은 `.thread .pagination .page-item .page-link` 처럼 Bootstrap(`.page-link`, `.active > .page-link`) 보다 높은 명시도로 테두리 제거, 활성 페이지 #fe4a51

### F307 - 메인 페이지 결합
- 01~05 의 마크업과 스타일을 하나의 `06-main.html` 로 결합
- `:root` 의 CSS 변수(`--point-color` 등)와 공통 `.section-title` 로 폰트·색상·간격을 통일
- Navbar 메뉴를 각 섹션 앵커(`#popular-thread`, `#genre`)로 연결하고 `scroll-behavior: smooth` 적용

### F308 - 로그아웃 확인 Modal
- Navbar 의 "로그아웃" 에 `data-bs-toggle="modal" data-bs-target="#logoutModal"`
- 헤더 우측 상단 `btn-close`, 본문 `text-center` 로 메시지와 취소 / 로그아웃 버튼 출력
- 세 버튼 모두 `data-bs-dismiss="modal"`, backdrop 기본값으로 Modal 바깥 클릭 시 닫힘
- 결과물 예시처럼 화면 상단 쪽(`margin-top: 9rem`)에 폭 450px 로 표시

### F309 (심화) - 베스트셀러 오버랩
- Bestseller 섹션에 `margin-top: -130px; position: relative; z-index: 5;` 를 주어 도서 이미지(220px)의 절반 정도가 Hero 위에 걸치도록 배치하고, 제목 "베스트셀러" 는 Hero 아래 흰 배경에 오도록 위치 조정
- Hero 콘텐츠가 가려지지 않게 Hero 에 `padding-bottom` 을 주고, AI 추천 섹션의 상단 여백을 줄여 간격 재조정
- 모바일에서는 제목이 Hero 이미지 위에 올라가 읽기 어려워지므로 오버랩 없이 배치

### F310 (심화) - Genre List CSS Grid
- `grid-template-columns: 14fr 9fr 14fr 9fr 9fr;` 로 넓은 열과 좁은 열을 섞고, 컨테이너에 `aspect-ratio: 546 / 335` + `grid-template-rows: repeat(4, minmax(0, 1fr))` 를 주어 결과물 예시와 같은 비율 유지
  - `minmax(0, 1fr)` 대신 `1fr` 을 쓰면 원본 이미지(수천 px)의 크기 때문에 행 높이가 늘어날 수 있음
- 각 아이템에 `grid-column` / `grid-row` 의 `span` 을 다르게 지정해 크기와 위치를 다양하게 배치
- 576px 미만에서는 1열 + 정사각형으로 전환

### F311 (심화) - 도서 상세 페이지 (채식주의자)
- 메인과 동일한 Navbar / 로그아웃 Modal 유지
- 왼쪽 컬럼 `col-lg-5`, 오른쪽 컬럼 `col-lg-6 offset-lg-1`
- `min-height: 100vh` Hero 에 `assets/book_detail/book_cover.jpg` 배경, `linear-gradient(to right, 거의 검정 → 거의 투명)` 오버레이
- 왼쪽 컬럼: 제목, Bootstrap Icons `bi-archive` 가 들어간 "담기" 버튼, 도서 소개, 작가 소개
- 오른쪽 컬럼: `nav-tabs` 2개 탭
  - 대여 가능 도서관: Google Map `iframe` (국회도서관)
  - 쓰레드: 제목 / 작성자 / 좋아요 수 리스트 + pagination + "쓰레드 작성" 버튼

## 3. 실행 화면

> Chrome 에서 실행한 화면 캡쳐입니다. (desktop: 1280px / mobile: 390px, 576px 미만)

### F301, F302 - Navbar & Hero (`01-navbar.html`)

| Desktop | Mobile | Mobile - 토글 메뉴 펼침 |
| :-: | :-: | :-: |
| ![](screenshots/01-navbar_desktop.jpg) | ![](screenshots/01-navbar_mobile.jpg) | ![](screenshots/01-navbar_mobile_menu_open.jpg) |

### F303 - Bestseller (`02-bestseller.html`)

| Desktop | Mobile |
| :-: | :-: |
| ![](screenshots/02-bestseller_desktop.jpg) | ![](screenshots/02-bestseller_mobile.jpg) |

### F304 - AI Recommendation (`03-ai_recommendation.html`)

| Desktop | Mobile |
| :-: | :-: |
| ![](screenshots/03-ai_recommendation_desktop.jpg) | ![](screenshots/03-ai_recommendation_mobile.jpg) |

### F305 - Genre List / Flexbox (`04-genre_list.html`)

| Desktop | Mobile |
| :-: | :-: |
| ![](screenshots/04-genre_list_desktop.jpg) | ![](screenshots/04-genre_list_mobile.jpg) |

### F306 - Popular Thread (`05-popular_thread.html`)

| Desktop | Mobile |
| :-: | :-: |
| ![](screenshots/05-popular_thread_desktop.jpg) | ![](screenshots/05-popular_thread_mobile.jpg) |

### F307, F309 - 메인 페이지 (`06-main.html`)

| Desktop | Mobile |
| :-: | :-: |
| ![](screenshots/06-main_desktop.jpg) | ![](screenshots/06-main_mobile.jpg) |

### F308 - 로그아웃 확인 Modal (`06-main.html`)

![](screenshots/08-logout_modal_desktop.jpg)

### F310 - Genre List / CSS Grid (`04-genre_list_grid.html`)

| Desktop | Mobile |
| :-: | :-: |
| ![](screenshots/04-genre_list_grid_desktop.jpg) | ![](screenshots/04-genre_list_grid_mobile.jpg) |

### F311 - 도서 상세 페이지 (`07-book_detail.html`)

| Desktop - 대여 가능 도서관 탭 | Desktop - 쓰레드 탭 |
| :-: | :-: |
| ![](screenshots/07-book_detail_desktop.jpg) | ![](screenshots/07-book_detail_thread_tab_desktop.jpg) |

| Mobile - 대여 가능 도서관 탭 | Mobile - 쓰레드 탭 |
| :-: | :-: |
| ![](screenshots/07-book_detail_mobile.jpg) | ![](screenshots/07-book_detail_thread_tab_mobile.jpg) |

## 4. 학습한 내용

- **`@font-face` 의 `format()` 힌트**: 스켈레톤의 `format("ttf")` 는 유효한 값이 아니라 브라우저가 해당 src 를 무시해 폰트가 적용되지 않았다. TrueType 파일은 `format("truetype")` 으로 지정해야 한다.
- **반응형 breakpoint**: Bootstrap 의 `sm` = 576px. `navbar-expand-sm`, `d-sm-none`, `row-cols-sm-3` 처럼 클래스만으로 "576px 미만/이상" 요구사항을 처리할 수 있었다. 직접 미디어 쿼리를 쓸 때는 Bootstrap 과 같은 기준을 맞추기 위해 `max-width: 575.98px` 를 사용했다.
- **CSS 명시도**: Bootstrap 클래스를 덮어쓸 때 `!important` 대신 상위 선택자를 붙여 명시도를 높이는 방식이 유지보수에 유리하다.
- **Flexbox vs Grid**: 같은 장르 목록을 Flexbox(1차원, 균일한 4열)와 Grid(2차원, span 으로 크기 변화)로 각각 구현하며 차이를 체감했다.
- **오버랩 레이아웃**: `transform` 은 레이아웃 흐름에 영향을 주지 않아 아래 섹션에 빈 공간이 남지만, 음수 `margin-top` 은 흐름 자체를 당겨 다음 섹션 위치가 자연스럽게 재조정된다.

## 5. 어려웠던 부분 / 느낀 점

### 최기영

**어려웠던 부분**

- **폰트가 적용되지 않는 문제**
  스켈레톤 그대로 작성했는데 GmarketSans, SBAggro 폰트가 화면에 전혀 반영되지 않았습니다. CSS 문법 오류도 없고 파일 경로도 맞아서 한참 헤맸는데, 원인은 `@font-face` 의 `format("ttf")` 였습니다. 브라우저는 모르는 format 힌트가 붙은 src 를 아예 건너뛰기 때문에 에러 없이 조용히 무시되고 있었습니다. `format("truetype")` 으로 고친 뒤에야 폰트가 적용됐고, 개발자 도구에서 `document.fonts` 의 로드 상태를 확인하는 방법도 이번에 처음 써 보았습니다.

- **결과물 예시와 "똑같이" 만들기**
  처음에는 요구사항 문장만 맞추면 된다고 생각했는데, 결과물 예시 그림과 비교해 보니 간격이나 크기가 미묘하게 달랐습니다. 눈대중으로는 계속 어긋나서 그림 속 도서 이미지(150×220px 고정)처럼 크기가 정해진 요소를 기준으로 캡처 배율을 역산하고, 제 페이지를 같은 배율로 렌더링해 나란히 놓고 비교했습니다. 그 과정에서 표지 사이 간격(24px = Bootstrap 기본 gutter), Next 버튼 크기, 메뉴 간격 같은 값을 하나씩 맞춰 나갔습니다.
  다만 예시는 Mac 에서, 저는 Windows 에서 확인해서 같은 `font-size` 라도 한글 글꼴 폭이 달라 줄바꿈 위치가 다르게 나오는 부분은 맞출 수 없었습니다. 같은 CSS 라도 OS 와 글꼴에 따라 결과가 달라질 수 있다는 것을 체감했습니다.

- **베스트셀러 오버랩 (F309)**
  처음에는 섹션을 흰 카드로 감싸서 올렸는데, 명세 예시는 카드 없이 표지만 Hero 위에 걸쳐 있었습니다. 카드를 없애니 이번에는 "베스트셀러" 제목이 어두운 Hero 이미지 위에 겹쳐 보이지 않았습니다. 음수 `margin-top` 으로 걸침 정도를 조절하고 제목에 별도 여백을 주어 제목만 Hero 아래 흰 배경에 오도록 조정했으며, 모바일에서는 같은 문제 때문에 오버랩을 적용하지 않았습니다.

- **CSS Grid 비율 (F310)**
  `grid-auto-rows` 를 고정값으로 주니 화면 폭에 따라 그리드가 납작해져 예시와 비율이 달랐습니다. 컨테이너에 `aspect-ratio` 를 주고 행을 `repeat(4, minmax(0, 1fr))` 로 나눠 해결했는데, `minmax(0, 1fr)` 대신 `1fr` 을 쓰면 수천 px 짜리 원본 이미지 크기 때문에 행이 늘어날 수 있다는 점이 새로웠습니다.

**생성형 AI 활용**

- 명세서 PDF 를 요구사항 단위로 정리하고, 각 섹션의 초안 코드를 만드는 데 생성형 AI(Claude)를 활용했습니다.
- AI 가 만든 결과를 그대로 쓰지 않고, 브라우저에서 데스크톱/모바일 화면을 직접 확인하며 명세와 다른 부분을 찾아 수정했습니다. 실제로 AI 가 "보기 좋게" 하려고 추가한 카드, 그림자, Footer, hover 효과 등이 명세에 없는 요소여서 다시 걷어내야 했습니다.
- AI 는 빠르게 초안을 만들어 주지만, 요구사항에 맞는지 판단하고 검증하는 것은 결국 제 몫이라는 것을 느꼈습니다.

**느낀 점**

Bootstrap 클래스만으로 반응형 레이아웃 대부분을 만들 수 있다는 점이 편리했지만, 결과물을 명세에 정확히 맞추려면 Bootstrap 이 내부적으로 어떤 값(breakpoint 576px, gutter 1.5rem, `.page-link` 명시도 등)을 쓰는지 알아야 했습니다. "대충 비슷하게" 와 "명세대로" 사이에 생각보다 많은 디테일이 있다는 것을 배웠고, 다음 프로젝트에서는 처음부터 예시 화면을 기준으로 수치를 잡고 시작하려고 합니다.

### 박영준

압도적인 동료의 캐리형 리드 덕분에 이번 프로젝트를 성공적으로 완성할 수 있었습니다.

Bootstrap 5.3과 CSS Grid 및 Flexbox를 활용해 다양한 반응형 웹 레이아웃을 직접 구현하며 퍼블리싱 역량을 탄탄하게 다질 수 있었습니다. 특히 베스트셀러 오버랩 효과와 상세 페이지의 탭 구조처럼 세밀한 디자인 요소를 적용하는 과정에서 레이아웃 흐름과 CSS 명시도의 중요성을 깊이 깨달았습니다.

또한, 폰트 파일 포맷 설정 같은 사소한 에러를 주도적으로 해결하며 실무적인 디테일의 가치를 배웠고, 모바일과 데스크톱을 모두 아우르는 유연한 UI/UX 설계 안목을 기를 수 있었습니다. 팀원과 함께 구현 방식을 공유하고 피드백을 나누며 협업의 즐거움을 느꼈으며, 생성형 AI를 활용해 시행착오를 줄이고 개발 효율을 극대화하는 경험도 할 수 있었습니다.

이번에 완성한 ThRead 서비스를 바탕으로 앞으로 더욱 고도화된 웹 애플리케이션 개발에 자신감 있게 도전하고 싶습니다.

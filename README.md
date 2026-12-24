# 🛍️ RiderRap — K-뷰티 드롭십 판매 페이지 시안 (데모)

재고 없이 K-뷰티를 파는 **드롭십 스토어프런트 시안**입니다. `riderrap-platform`(글로벌 커머스 생태계 데모)과 별개의 새 프로젝트이며, 기존 사이트는 건드리지 않았습니다.
`index.html` 하나에 HTML·CSS·JS가 모두 들어 있는 정적 사이트(외부 요청 0)이고, **모든 상품·가격·공급가·수치는 가상의 예시**입니다. 주문서는 화면 시연용이며 실제 서버 전송·결제·배송이 없습니다.

> ⚠️ 데모 안내 — 상품명·판매가·권장 소매가·공급가·마진율·배송 예상일은 모두 예시 데이터입니다. 브랜드 실명·로고·실제 상품 사진은 쓰지 않았고, 상품 이미지는 CSS 그라디언트 + 인라인 SVG 플레이스홀더입니다. 실제 공급가·재고·배송 조건은 공급사 카탈로그에서 확인해야 합니다.

## 구성 (섹션 순서)

1. **상단 DEMO 안내 바 + 헤더** — 로고(RiderRap · DROPSHIP), 섹션 내비, 장바구니 버튼(수량 배지), 모바일 햄버거 메뉴
2. **히어로** — "재고 없이, *오늘부터* 파는 K-뷰티." + 예시 상품 카드 3장·마진 칩 + 지표 3종(70+ 브랜드 · 2,000+ 상품 · 0원 선투자) + CTA "카탈로그 보기"
3. **작동 방식 4단계** — ① 상품 고르기 ② 고객 주문 ③ 공급가+배송비 결제 ④ 한국에서 고객에게 직배송 + "공급사 수수료 0원" · "배송비는 주문당 1회 고정" 안내
4. **카탈로그** — 데모 예시 데이터 안내 배너, 카테고리 필터 6개(전체/스킨케어/마스크·패드/선케어/메이크업/헤어·바디), 예시 상품 24종. 카드마다 판매가·권장 소매가(취소선)·할인율·공급가(예시)·예상 마진율·배송 예상일 배지(`배송 9~12일`, 미국 ACI Express 기준)
5. **마진 계산기** — 두 가지 모드(목표 마진율 → 권장 판매가 / 판매가 → 마진율), 공급가·공급사 배송비(주문당)·고객 배송비(주문당) 입력, 슬라이더·숫자 동기화, 즉시 계산, **HYPERCAPE 공식 예시 프리셋**(고객 $45+배송 $8=$53, 공급가 $18+배송 $3=$21 → 마진 $32, 60.4%)
6. **장바구니 + 주문서(데모)** — 수량 조절·삭제·전체 비우기, 상품 합계·배송비(주문당 1회 $8)·주문 합계, `localStorage` 유지. 주문서: 이름·이메일·배송 국가(미국/캐나다/영국/호주/일본/기타)·배송지·메모 → 검증 → **데모 접수 완료 화면**(접수번호 `RRD-YYMMDD-NNNN`, 주문 요약, 배송 예상). 실제 서버 전송·결제 없음(제출 시 네트워크 요청 0건)
7. **배송·관세 안내** — 미국 ACI Express 9~12영업일 / 기타 국가 FedEx·DHL 3~5영업일 / K-Packet 2~3주(미국 제외·캐나다 포함) / 출고 0~2영업일 / 3.5kg 초과 추가 요금 / 관세·부가세·통관 수수료 수입자(고객) 부담
8. **소싱 파트너 비교 표** — HYPERCAPE · OriginDrop · Seoulia(Shopify Collective) 공개 조건 비교(2026-12-25 확인 기준, 출처 링크 포함)
9. **FAQ 아코디언 6문항** — 재고·결제·배송·관세·반품·시작 방법(단일 열림, `aria-expanded`)
10. **푸터** — 데모·참고용 안내, 섹션 링크

- 한국어 기본. 상단 `KO | EN` 토글은 플랜에서 "선택(시간 되면)"이라 이번 시안에는 넣지 않았습니다.
- 모션: `IntersectionObserver` 스크롤 등장(`prefers-reduced-motion` 존중), 헤더 스크롤 상태, 토스트.

## 파일

- `index.html` — 사이트 전체 (자체 완결, 외부 스크립트·폰트·이미지 CDN 없음, 파비콘은 data URI SVG)
- `vercel.json` — Vercel 정적 배포 설정(cleanUrls + 보안 헤더)
- `.nojekyll` — GitHub Pages에서 Jekyll 처리 방지
- `README.md` — 이 문서

## 배포

- GitHub 저장소: <https://github.com/cmj6517/riderrap-dropship> (public, `main`)
- GitHub Pages: <https://cmj6517.github.io/riderrap-dropship/> (`main` 브랜치 루트)
- Vercel 프로덕션: <https://riderrap-dropship.vercel.app/> (GitHub `main` 연동 자동 배포)
- Vercel 원클릭 Import: <https://vercel.com/new/import?s=https%3A%2F%2Fgithub.com%2Fcmj6517%2Friderrap-dropship>
- 로컬 단일 HTML 백업: `downloads/riderrap-dropship.html`
- 보고용 스크린샷: `downloads/riderrap-dropship-desktop.png`(1440×900), `downloads/riderrap-dropship-mobile.png`(390×844)

## QA (Playwright, `qa/riderrap_dropship_qa.py`)

세 환경(로컬 HTTP 서버 / GitHub Pages / Vercel)에서 같은 스크립트를 돌립니다.

```bash
export LD_LIBRARY_PATH="/workspace/.pw-libs/usr/lib/x86_64-linux-gnu"
RRDS_TAG=local  RRDS_URL=http://127.0.0.1:8765/index.html python3 qa/riderrap_dropship_qa.py
RRDS_TAG=pages  RRDS_URL=https://cmj6517.github.io/riderrap-dropship/ python3 qa/riderrap_dropship_qa.py
RRDS_TAG=vercel RRDS_URL=https://riderrap-dropship.vercel.app/ python3 qa/riderrap_dropship_qa.py
```

검사 항목(126): 로드·오류 0·외부 요청 0, 히어로 카피·지표·CTA, 4단계, 카탈로그 24종·필터 6개·마진율 계산·플레이스홀더 이미지, 계산기 두 모드·프리셋($32)·경계값, 장바구니 수량·주문당 배송비 1회·localStorage 유지, 주문서 검증·접수번호·무전송, 배송·관세 문구, 파트너 비교 표, FAQ 아코디언, 금지 상호 0건, 라벨·접근성, 5개 뷰포트 가로 넘침 0, 모바일 메뉴·2열 그리드·접수.

| 환경 | 결과 | 리포트 |
|---|---|---|
| 로컬 (HTTP 서버) | **126/126 통과** | `qa/riderrap-dropship/report-local.json` |
| GitHub Pages | **126/126 통과** | `qa/riderrap-dropship/report-pages.json` |
| Vercel | **126/126 통과** | `qa/riderrap-dropship/report-vercel.json` |

스크린샷: `qa/riderrap-dropship/shots-{local,pages,vercel}/`

## 미확인·가정

- 상품 24종의 이름·가격·공급가·마진율은 전부 가상의 예시입니다(브랜드 실명·실제 사진 없음).
- 파트너 비교 표는 2026-12-25 공개 페이지 기준이며, 요금·조건은 바뀔 수 있습니다. OriginDrop·Seoulia의 MOQ는 공개 조건에서 확인되지 않아 "표기 확인 안 됨"으로 두었습니다.
- 데모 배송비 $8/주문은 HYPERCAPE 공식 예시(고객 배송 $8)를 따른 화면용 값이며, 실제 배송비는 스토어에서 직접 설정합니다.
- 실제 공급사 계정 연동·결제·주문 전송·재고 동기화는 이 시안 범위 밖입니다.

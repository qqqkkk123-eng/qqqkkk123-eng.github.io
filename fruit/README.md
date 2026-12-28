# 🍓 청과시장 과일 시세 & 선별 가이드

- 라이브 주소: https://qqqkkk123-eng.github.io/fruit/
- 저장소: `qqqkkk123-eng/qqqkkk123-eng.github.io` 의 **`fruit/` 폴더** (루트의 비밀본 백과 파일은 건드리지 않음)

## 파일 구성

| 파일 | 역할 | 바뀌는 빈도 |
|---|---|---|
| `index.html` | 화면·스타일·스크립트 (한 파일, 빌드 도구 없음) | 거의 없음 |
| `data.json` | **매일 바뀌는 시세**: 기준일(as_of), 갱신 시각, 변동 하이라이트, 과일 14종의 가격·환산·등급별 경락가·시세 흐름 | 매일 |
| `guide.json` | 선별법·작업 팁·보관·제철 달력·경매 시간·용어·시세 사이트·구매처 목록 | 거의 없음 |

`data.json`과 `guide.json`은 과일 `id`(strawberry, mango, blueberry, shine_muscat, lemon, orange, grapefruit, lime, kiwi, banana, apple, cherry, fig, peach)로 이어집니다.

## 매일 시세 갱신 방법

1. `data.json`만 수정합니다.
   - `as_of`: 기준일 `"YYYY-MM-DD"` (상단 기준일 칩·배너에 표시)
   - `as_of_note`: 기준 시각·최근 거래일 설명 (한 줄)
   - `updated_at`: `"YYYY-MM-DD HH:MM KST"`
   - `highlights[]`: `{id, emoji, name, dir, label, text}` — `dir`은 `up` / `down` / `flat` / `off`, 누르면 해당 과일 상세가 열림
   - `fruits[]`: `price_text`, `amount`, `per_100g_text`, `per_100g_value`(숫자, 정렬용), `per_piece`, `memo`, `date`, `status`, `status_type`(`in` 국산·제철 / `imported` 수입 / `off` 비수기), `delta {dir, label}`, `price_rows[]`, `price_extra`, `trend`, `sources`
2. 저장한 뒤 `fruit/` 폴더로 복사하고 push:

```bash
cd working/gh-pages
cp ../fruit-market-web/index.html ../fruit-market-web/data.json ../fruit-market-web/guide.json fruit/
git add fruit
git commit -m "시세 갱신 YYYY-MM-DD"
git push origin main
```

3. 1~2분 뒤 https://qqqkkk123-eng.github.io/fruit/ 를 새로고침하면 반영됩니다. (사이트는 `data.json?t=타임스탬프`로 `no-store` 요청을 보내 캐시에 걸리지 않습니다.)

## 참고

- `build_data.py`는 처음 만들 때 `working/fruit_market_guide.json` → `data.json` + `guide.json`을 만든 스크립트입니다. 매일 갱신에는 필요 없습니다.
- `test_site.py`는 Playwright(390px·1280px) 검증 스크립트입니다. 로컬: `python3 test_site.py http://127.0.0.1:8765 local`, 라이브: `python3 test_site.py https://qqqkkk123-eng.github.io/fruit live`.
- 외부 링크(오늘가락·도매시세·가락시장 낙찰가·쿠팡·마켓컬리·SSG·네이버쇼핑·제빵상회 등)는 모두 검색어를 붙인 URL이며 2026-12-28에 형식을 확인했습니다. 사이트 개편으로 주소가 바뀌면 `guide.json`의 `link_templates`만 고치면 됩니다.
- 가격은 가락시장 도매 경락가(등급 평균·보통 나간 값)로, 중도매인 마진·운송비는 포함하지 않습니다.

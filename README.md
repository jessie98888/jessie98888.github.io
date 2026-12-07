# 피클 비서실 — 16비트 도트 오피스

Jessie 님 한 사람만 쓰는 모바일 대시보드. 16비트 도트로 그린 비서실 방 위에
오늘 할 일·진행 중인 일·확인 대기·메모를 얹었습니다.

- **히어로**: 생성한 16비트 아이소메트릭 방 이미지를 WebP로 압축해 `index.html`에 base64로 내장
  (외부 이미지 파일 없음, 단일 HTML).
- **상단 요약**: 오늘 / 진행 / 확인 대기 건수 배지.
- **2열 카드 그리드**: 카드를 누르면 바텀시트가 열리고, 항목을 다시 누르면 상세 설명.
- **하단 탭**: 홈 / 진행중 / 대기중 / 메모. `safe-area-inset-bottom` 대응.
- **홈 화면에 추가**: `apple-mobile-web-app-capable`, `apple-touch-icon`(180px PNG Data URI),
  `viewport-fit=cover`, `theme-color` 포함. Safari 공유 → 홈 화면에 추가로 앱처럼 열립니다.

## 데이터 갱신

`index.html`의 아래 블록만 매일 아침 교체하면 됩니다.

```js
var DASHBOARD_DATA = {
  updatedAt: "2026-12-07T21:10:00+09:00",
  summary: { today: 3, inProgress: 4, waiting: 4 },
  today: [...], inProgress: [...], waiting: [...], notes: [...]
};
```

항목 형식: `{ id, t, tag, state, note, detail: [] }`,
`state`는 `done | todo | live | wait | note`. 카드 개수와 배지는 배열 길이에서 자동 계산됩니다.

## 개인정보

이 저장소는 **Public**입니다. 실제 전화번호, 집 주소·동호수, 타인 실명,
구체적인 병원명·업체명·프로그램명·정확한 금액은 데이터에 넣지 않습니다.
`DASHBOARD_DATA`는 추상화된 현황만 담습니다.

## 저장 위치

내 메모·체크리스트는 **브라우저 `localStorage`에만** 저장됩니다.
서버·DB·계정·추적 없음. 키는 `pickleOffice.memo.v1`, `pickleOffice.todos.v1`.
이전 아지트 보드(`agit.todos.v1`, `agit.memo.v1`)에 남아 있던 내용은
첫 방문 때 한 번만 자동으로 옮겨옵니다(`pickleOffice.migrated.v1`).

## 배포

`main` 브랜치에 올리면 GitHub Pages(`Deploy from a branch`, `main` / root)로 서비스됩니다.

```bash
git add index.html README.md
git commit -m "피클 비서실: 16비트 도트 대시보드로 리뉴얼"
git push origin main
```

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체 (HTML + CSS + JS + 내장 이미지, 외부 의존은 Google Fonts뿐) |
| `assets/`, `mobile-check.html` | 이전 디자인 시절 파일 (현재 페이지에서 사용하지 않음) |
| `.nojekyll` | Jekyll 처리 방지 |

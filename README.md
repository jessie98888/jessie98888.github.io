# Jessie's Agit — Yong의 비서실

Yong이 지키는 작은 스튜디오. Jessie 님 한 사람만 쓰는 정적 웹페이지입니다.

- **장면**: 모던 부티크 오피스 인테리어 일러스트 3장(낮·노을·심야)을 배경으로 깔고,
  그 위에 투명 인터랙티브 핫스팟·말풍선·조명·보드 UI를 얹었습니다.
- **Yong**: 시안 몸체 + 라임 귀/입 + 하얀 눈. 소품을 누르면 그 앞으로 걸어가 말풍선으로 대사.
  뒤쪽으로 갈수록 작아지는 깊이 스케일, 걷기 스텝, 좌우 반전, 눈 깜빡임.
- **모드**: 업무 중 / 기획·영감 / 커피 타임 / 휴식 중 — 대사·동선·빛의 결이 함께 바뀜
- **조명**: 낮 / 노을 / 심야 — 배경 이미지가 크로스페이드되고 페이지 테마(라이트↔다크)도 함께 전환
- **보드**: 할 일 추가·완료·삭제, 빠른 메모 자동 저장. 모바일에서는 요약 카드가 함께 보임
- **반응형**: 데스크톱 16:9 / 아이폰 세로 16:10 + 소품 바로가기 칩

## 저장 위치

할 일·메모·모드·조명 설정은 **브라우저 `localStorage`에만** 저장됩니다.
서버·DB·계정·추적 없음. 저장 키는 `agit.todos.v1`, `agit.memo.v1`, `agit.mode.v1`, `agit.mood.v1`, `agit.seen.v1`.
브라우저 데이터를 지우면 함께 지워집니다.

## 배포

`main` 브랜치에 올리면 GitHub Pages(`Deploy from a branch`, `main` / root)로 그대로 서비스됩니다.
`.github/workflows/pages.yml`은 Actions 방식으로 돌릴 때를 위한 사본입니다(index.html + assets/).

```bash
git add .
git commit -m "Jessie's Agit: boutique studio office"
git push origin main
```

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체 (HTML + CSS + JS, 외부 의존은 Google Fonts뿐) |
| `assets/office-bg.webp` | 낮 장면 (1672×941) |
| `assets/office-bg-dusk.webp` | 노을 장면 |
| `assets/office-bg-night.webp` | 심야 장면 |
| `assets/*.png` | 원본 PNG (저장소에는 올리지 않음, `.gitignore`) |
| `dev/` | 이전 디자인 기준 검사 스크립트 (참고용) |
| `.nojekyll` | Jekyll 처리 방지 |

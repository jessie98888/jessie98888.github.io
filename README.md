# Jessie's Agit — Yong의 비서실

Yong이 지키는 작은 아지트. Jessie 님 한 사람만 쓰는 정적 웹페이지입니다.

- **밖에서 보이는 것**: 아지트 방 하나 (창밖 서울 시티뷰, 네온사인 `JESSIE'S AGIT`, 원목 데스크·모니터, 커피 스테이션, 책장, 화분, 코르크 보드, 빈백, 러그)
- **Yong**: 시안 몸체 + 라임 귀/입 + 하얀 눈. 소품을 누르면 그 자리로 걸어가 말풍선으로 대사
- **모드**: 업무 중 💻 / 기획·영감 ✨ / 커피 타임 ☕ / 휴식 중 🌙 — 대사, 조명, 캐릭터 동선이 함께 바뀜
- **조명**: 낮 ☀️ / 노을 🌇 / 심야 🌙 (창밖 하늘·별·도시 불빛·무드 레이어 전환)
- **보드**: 할 일 추가·완료·삭제, 빠른 메모 자동 저장. 코르크 보드에 미완료 할 일이 최대 3개까지 붙음
- **반응형**: 데스크톱(16:9)과 아이폰 세로(3:4)에서 각각 다른 배치로 다시 그려짐

## 저장 위치

할 일·메모·모드·조명 설정은 **브라우저 `localStorage`에만** 저장됩니다.
서버·DB·계정·추적 없음. 저장 키는 `agit.todos.v1`, `agit.memo.v1`, `agit.mode.v1`, `agit.mood.v1`, `agit.seen.v1`.
브라우저 데이터를 지우면 함께 지워집니다.

## 배포

`main` 브랜치에 올리면 `.github/workflows/pages.yml`이 GitHub Pages로 배포합니다.

```bash
# 저장소 루트가 이 폴더입니다 (index.html이 최상위)
git init -b main
git remote add origin https://github.com/<owner>/<repo>.git
git add .
git commit -m "Jessie's Agit: hideout room"
git push -u origin main
```

Pages 소스가 `GitHub Actions`가 아니라 `Deploy from a branch`로 설정돼 있다면
`main` / `/ (root)`를 그대로 쓰면 됩니다. (필요 없는 파일은 `.nojekyll`로 걸러집니다.)

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체 (HTML + CSS + JS, 외부 의존은 Google Fonts뿐) |
| `.nojekyll` | Jekyll 처리 방지 |
| `.github/workflows/pages.yml` | GitHub Pages 배포 워크플로 (index.html만 artifact로 올림) |
| `deploy.sh` | 저장소가 준비된 뒤 푸시 + Pages 활성화 + URL 확인 |

## 개인정보

이 저장소에는 이름 표기(`JESSIE'S AGIT`, `Yong`)만 들어 있습니다.
전화번호·생일·주소·사업 정보·타인 이름은 넣지 않았습니다.

---

Yong의 아지트 · jessie98888.github.io

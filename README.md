# Body Balance Diet Agent

GitHub Pages에 올려서 갤럭시에서 홈 화면 설치형 PWA로 사용할 수 있게 정리한 앱입니다.

## 포함 기능

- 신체 프로필 저장
- 하루 식단/운동 기록
- 다이어트 진행 상태 분석
- 식단 보완/감소 제안
- 운동 추천 및 건강 관리 조언
- PWA 설치 지원
- 로컬 백업 내보내기 / 불러오기

## 이 폴더만 GitHub 저장소로 쓰면 됩니다

현재 상위 작업 폴더에는 무관한 큰 파일이 많아서, GitHub에는 이 `body-balance-pages-app` 폴더 내용만 올리는 것이 안전합니다.

## 빠른 배포 순서

1. GitHub에서 새 공개 저장소를 만듭니다.
2. 이 폴더 안의 파일만 새 저장소 루트에 업로드합니다.
3. `main` 브랜치로 푸시합니다.
4. GitHub 저장소의 `Settings > Pages`에서 소스를 `GitHub Actions`로 둡니다.
5. Actions 배포가 끝나면 `https://<계정명>.github.io/<저장소명>/` 형태의 링크가 생성됩니다.

## 로컬에서 git으로 올리는 예시

```bash
git init
git branch -M main
git add .
git commit -m "Add Body Balance Diet Agent PWA"
git remote add origin https://github.com/<YOUR_ID>/<YOUR_REPO>.git
git push -u origin main
```

## 갤럭시에서 설치하는 방법

1. GitHub Pages 링크를 삼성 인터넷 또는 크롬으로 엽니다.
2. 앱 안의 `홈 화면에 설치` 버튼을 누르거나 브라우저 메뉴의 `홈 화면에 추가`를 사용합니다.
3. 설치 후에는 일반 앱처럼 실행됩니다.

## 파일 구성

- `index.html`: 메인 앱
- `manifest.webmanifest`: 설치형 앱 설정
- `sw.js`: 오프라인 캐시용 서비스 워커
- `.github/workflows/deploy-pages.yml`: GitHub Pages 자동 배포
- `.nojekyll`: Pages 정적 서빙 보조

## 주의

- 사용자의 건강 데이터는 브라우저 `localStorage`에 저장됩니다.
- 같은 기기/브라우저가 아니면 자동 동기화되지 않습니다.
- 다른 기기로 옮길 때는 앱의 `백업 내보내기` 기능을 사용하세요.

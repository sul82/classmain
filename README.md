# ✏️ 오늘의 수업 준비

초등학교 수업 시간에 큰 화면(TV·모니터)에 띄워두고 쓰는 칠판 스타일 타이머 & 바로가기 대시보드입니다.

🔗 **데모 보기:** GitHub Pages 배포 후 `https://<사용자명>.github.io/<저장소명>/`

## 주요 기능

### ⏱ 타이머
- 1 / 3 / 5 / 10 / 15 / 20분 버튼으로 빠르게 설정, 분·초 직접 입력도 가능
- 시작 / 일시정지 / 초기화
- 분필로 그린 듯한 원형 타이머 링 (남은 시간이 줄어들수록 분필 가루가 흩날리는 효과)
- **10초 전부터** 매초 경고음이 울리고 링이 주황색으로 바뀌며 펄스 효과
- **시간 종료 시** "펑!" 소리와 함께 링이 붉게 깜빡이고, 창 제목이 깜빡이며 알려줌

### 🔗 바로가기
큰 카드 버튼으로 수업에서 자주 쓰는 사이트를 새 탭으로 엽니다.

| 사이트 | 용도 |
|---|---|
| [Canva](https://www.canva.com) | 디자인·자료 제작 |
| [띵커벨](https://www.tkbell.co.kr) | 퀴즈·토의 |
| [클래스툴](https://ctool.co.kr) | 실시간 수업 |
| [네이버](https://www.naver.com) | 검색·자료 |
| [구글](https://www.google.com) | 검색·번역 |

## 사용 방법

별도 설치나 빌드 과정이 없습니다. `index.html` 파일을 웹 브라우저로 열기만 하면 바로 사용할 수 있습니다.

```bash
git clone https://github.com/<사용자명>/<저장소명>.git
cd <저장소명>
open index.html   # Windows는 index.html 더블클릭
```

## GitHub Pages로 배포하기

1. 이 저장소를 GitHub에 올립니다 (아래 "GitHub에 올리는 방법" 참고).
2. GitHub 저장소 페이지에서 **Settings → Pages**로 이동합니다.
3. **Source**를 `Deploy from a branch`로 설정하고, 브랜치는 `main`(또는 `master`), 폴더는 `/ (root)`를 선택한 뒤 **Save**를 누릅니다.
4. 잠시 후 `https://<사용자명>.github.io/<저장소명>/` 주소에서 바로 접속할 수 있습니다.

## GitHub에 올리는 방법 (처음이신 경우)

1. [github.com](https://github.com)에서 New repository로 새 저장소를 만듭니다. (README 없이 빈 저장소로 생성)
2. 아래 명령어를 이 폴더에서 실행합니다.

```bash
git init
git add .
git commit -m "첫 커밋: 수업 타이머 & 바로가기 대시보드"
git branch -M main
git remote add origin https://github.com/<사용자명>/<저장소명>.git
git push -u origin main
```

## 기술 스택

순수 HTML / CSS / JavaScript 단일 파일로 제작되어 별도 프레임워크나 빌드 도구가 필요 없습니다.
- 사운드: Web Audio API (알람음·종료음을 코드로 직접 생성)
- 폰트: [Gaegu](https://fonts.google.com/specimen/Gaegu), [Noto Sans KR](https://fonts.google.com/noto/specimen/Noto+Sans+KR) (Google Fonts)

## 커스터마이징

- 바로가기 링크·이름은 `index.html`의 `<div class="links-grid">` 안 `<a class="link-card ...">` 항목을 수정하면 됩니다.
- 타이머 기본 버튼(1/3/5/10/15/20분)은 `<div class="chip-row">` 안의 `data-min` 값을 수정해 바꿀 수 있습니다.
- 색상은 `<style>` 상단의 `:root` 변수(`--chalk-yellow`, `--chalk-coral` 등)에서 관리합니다.

## 라이선스

[MIT License](LICENSE) — 자유롭게 사용, 수정, 배포할 수 있습니다.

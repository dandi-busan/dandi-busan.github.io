# 단디 (DANDI)

부산 대학생 연합 기획팀 **단디**의 웹사이트입니다. 대충 말고, 단디.

- `index.html` 하나로 된 정적 사이트예요. 빌드 과정이 없어요.
- 화면은 세 개예요: About 단디(`#home`), 프로젝트(`#project`), 아카이브(`#archive`).

## 배포 (GitHub Pages)

1. 저장소의 **Settings → Pages**로 가요.
2. **Build and deployment → Source**를 `Deploy from a branch`로 두고, Branch는 `main` / `/ (root)`를 골라 **Save**를 눌러요.
3. 1~2분 뒤 `https://shy0un011-bit.github.io/dandi-busan/`에서 사이트가 열려요.

이후에는 `main` 브랜치에 파일을 올릴 때마다 자동으로 다시 배포돼요.

## 아카이브에 티셔츠 올리기

1. 착용 사진을 `archive/photos/` 폴더에 올려요. 파일 이름은 영문, 숫자, `-`, `_`만 써 주세요. (예: `2027-01-junho.jpg`)
2. `archive/shirts.json`에 한 줄씩 추가해요. 맨 아래에 추가한 것이 맨 앞에 보여요.

```json
[
  {
    "photo": "2027-01-junho.jpg",
    "line": "천천히 가도 간다",
    "name": "광안리 준호",
    "note": "입을 때마다 다짐이 생각나요",
    "berth": "PROJECT No.01 · 2027, 한 문장을 입다"
  }
]
```

사진은 참여자에게 게시 동의를 받은 것만 올려 주세요.

## 글꼴

- 본문: Noto Sans KR (Google Fonts)
- 큰 영문 타이포: Unbounded (Google Fonts)

디자인 시안에 쓴 **리틱체(REATIC)**는 라이선스상 폰트 파일의 재배포가 금지되어 있어서 이 저장소에는 넣지 않았어요. 리틱인더스트리에서 웹 사용 허락을 받으면 `fonts/` 폴더에 파일을 넣고, `index.html`의 `"Unbounded"`를 `"REATIC Wide"`로 바꾸고 `@font-face`를 추가하면 돼요.

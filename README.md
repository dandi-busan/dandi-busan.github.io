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
- 큰 타이포(워드마크, 전광판, 프로젝트 제목, 푸터): **리틱체(REATIC)**

리틱체 라이선스는 상업적 사용을 허용하지만 폰트 파일 자체의 재배포는 금지해요. 그래서 이 저장소에는 폰트 파일을 넣지 않고, 고정된 큰 글자만 리틱체로 **윤곽선을 따서 SVG 이미지**로 넣었어요. 방문자가 직접 입력하는 글자(티셔츠 미리보기 등)는 Noto Sans KR로 보여요.

큰 글자 문구를 바꾸려면 윤곽선을 다시 뽑아야 해요. Claude에게 요청하면 바꿔 드려요.

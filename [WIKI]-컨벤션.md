## 작업 흐름

이슈를 통한 브랜치 생성 -> 작업 -> PR 올리고 전체 코드 리뷰 -> dev로 merge -> 이슈 브랜치 삭제 -> 반복

## 커밋 컨벤션
```
### 제목(영어, 앞글자 대문자)
# [커밋 타입]: 작업 내용


### 본문
# (1)무엇(code)을 (2)왜 (3) 어떻게 수정했는지


### 꼬리말
# (선택)이슈 등 아래 작성
 
###[커밋 태그]
#FEAT: 기능을 추가 또는 수정
#ENV: 개발 환경을 추가 또는 수정 (eslint 변경, dockerfile 변경 등)
#FIX: 버그를 해결
#DOCS: 문서를 수정 (README.md 변경, swagger)
#STYLE: 코드 스타일 변경 (prettier, npm run lint 등)
#REFACT: 코드를 리팩토링, 기능은 같고 코드가 변경
#TEST: 테스트 코드를 추가 또는 수정
#MERGE: 풀 리퀘스트 머지할 경우
#CHORE: 단순오타
#WIP: working in process 아직 작업중인 내용 
```

### 커밋 템플릿 설정하는 법

개인마다 따로따로 설정

```
touch ~/.gitmessage.txt
vim ~/.gitmessage.txt
//위 내용 작성
git config --global commit.template ~/.gitmessage.txt
```

## 코드 컨벤션

### Prittier 설정 값

```
{
  "singleQuote": false,
  "semi": false,
  "tabWidth": 2,
  "printWidth": 80,
  "trailingComma": "all"
}
```

### ESLint 설정 값
```
{
  "extends": ["airbnb", "airbnb/hooks", "airbnb-typescript", "prettier"]
}
```


### 함수는 화살표 함수로

### 변수명은 카멜

### 컴포넌트는 파일명, 함수명을 파스칼

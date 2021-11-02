# 🐈 Git 전략
## 브랜치 전략

<div align="center">
  <img src="https://user-images.githubusercontent.com/72855455/139789941-9fae413f-911a-4097-8645-80cae5329f9d.png" width="70%"/>
</div>

`Github-flow` 전략을 사용합니다.

1. `feat#issue/팀원명`에서 기능을 작업합니다.
2. `feat#issue/팀원명`을 `main`에 합칩니다. 

- `feat#issue/팀원명` : 개발을 기능 및 이슈 단위로 나누어서 진행하기 위한 브런치입니다.
- `main` : feat에서 개발을 마친 브런치들이 merge 됩니다. 자동 배포를 통해 merge 될 때마다 바로 작업물을 확인합니다.

## 커밋 컨벤션
| Header | Contents |
| -------- | -------- |
| feat  | 새로운 기능 추가     | 
| fix   | 버그 수정     |
| docs  | 문서 수정     |
| style | 코드 포맷팅, 코드변경이 없는 경우 |
| refactor | 코드 리팩토링     |
| improve | 코드 개선     |
| test     | 테스트 코드, 리펙토링 테스트 코드 추가   |
| chore    | 빌드 업무 수정, 패키지 매니저 수정     |
| design   | HTML, CSS 등 디자인 작성 |
| init | 프로젝트 초기 설정 |

## PR 컨벤션

```
### 📗 작업 내역

> 구현 내용 및 작업 했던 내역
- 작업 내역 1
- 작업 내역 2
- 작업 내역 3
- 작업 내역 4

<br/>

### 📘 작업 유형

- 신규 기능 추가
- 버그 수정
- 리펙토링
- 문서 업데이트

<br/>

### 📝 PR 특이 사항

> PR을 볼 때 주의깊게 봐야하거나 말하고 싶은 점
- 특이 사항 1
- 특이 사항 2

<br/><br/>
```


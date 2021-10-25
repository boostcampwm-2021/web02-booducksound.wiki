# Git 전략

## 브랜치 전략

<div align="center">
  <img src="https://user-images.githubusercontent.com/72855455/138676813-a2079946-a3c0-4347-aeb5-440b431465d1.png" width="70%"/>
</div>

기본적으로 `Git-flow` 전략을 따릅니다.
- `main` : 배포를 위한 브런치로서, 리뷰를 마친 안정적인 버전이 존재하는 브런치입니다.
- `dev` : feature에서 개발을 마친 브런치들이 merge 됩니다.
- `feature/#issue` : 개발을 feature 단위로 나누어서 진행하기 위한 브런치입니다. 개발을 마친 feature 브랜치는 제거합니다.

## 커밋 컨벤션
| Header | Contents |
| -------- | -------- |
| feat  | 새로운 기능 추가     | 
| fix   | 버그 수정     |
| docs  | 문서 수정     |
| style | 코드 포맷팅, 코드변경이 없는 경우 |
| refactor | 코드 리펙토링     |
| test     | 테스트 코드, 리펙토링 테스트 코드 추가   |
| chore    | 빌드 업무 수정, 패키지 매니저 수정     |
| design   | HTML, CSS 등 디자인 작성 |


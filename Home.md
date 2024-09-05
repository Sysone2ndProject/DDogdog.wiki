# 코드 스타일 통일
```
intellij -> google java style guide 이용, Tab size,indent size -> 4로 고정
vsCode -> Prettier 기본설정 적용 
```
# 커밋 컨벤션

* 커밋은 다음 아래와 같은 규약을 기준으로 작성합니다.

```
Init: (프로젝트 초기 생성)
Feat: (새로운 기능 추가)
Refactor: (기존 코드 개선)
Fix: (버그 수정)
Docs: (문서 관련)
Style: (코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우 -> 스타일 변경)
Test: (테스트 관련 코드)
Build: (빌드 관련 파일 수정)
Ci: (CI 설정 파일 수정)
Perf: (성능 개선)
Chore: (그 외 자잘한 수정)
```


# 이슈 템플릿

이슈에 따른 브랜치 명은 다음을 따릅니다.
> [feature]/[이슈번호]-[간략한 작업 내용]
> ex) feature/1-front-myProfile


## PR

> `feature`, `refactor`, `fix` -> `main`


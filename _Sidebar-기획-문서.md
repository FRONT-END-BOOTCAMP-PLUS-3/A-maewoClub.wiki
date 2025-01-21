## 기획 문서

## 컨벤션 

**📌 Git Convention**

**🔵 Commit Convention**

- `init` : 처음 빌드
- `feat` : 새로운 기능 추가
- `fix` : 버그, 오류 해결
- `modify` : 코드 수정 (기능의 변화가 있을 때)
- `docs` : README나 WIKI 등의 문서 수정
- `remove` : 폴더 또는 파일 삭제, 쓸모없는 코드 삭제
- `rename` : 파일 이름 변경 또는 파일 이동시
- `refactor` : 기능 추가나 버그 수정이 없는 코드 변경 ( 코드 구조 변경 등의 리팩토링 )
- `style` : 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
- `design` : CSS 등 사용자 UI 디자인 변경
- `test` : 테스트 코드, 리팩토링 테스트 코드 추가
- `chore` : src 또는 test 파일을 수정하지 않는 기타 변경 사항 ( 빌드/패키지 매니저 설정 변경 등 )
- `merge` : merge 하는 경우
- `!BREAKING CHANGE` : 커다란 API 변경의 경우
- `!HOTFIX` : 급하게 치명적인 버그를 고쳐야 하는 경우

**커밋 예시**

**🔵 Branch Convention**

- git commit -m "커밋 태그: 커밋 내용 (#이슈번호)"
    - ex) `git commit -m "[feat] 회원가입 기능 구현 (#이슈 번호)"`
- `main` : 최종 배포
- `develop` : 주요 개발, main merge 이전에 거치는 branch
- `feat` : 각자 개발, 기능 추가
- `fix` : 에러 수정, 버그 수정
- `docs` : README, 문서
- `refactor` : 코드 리펙토링 (기능 변경 없이 코드만 수정할 때)
- `modify` : 코드 수정 (기능의 변화가 있을 때)

**브랜치 명 예시**

- feat/#이슈번호-기능 이름
    - ex) `feat/#198-login`

**🔵 Branch Strategy**

- Git-flow 전략을 기반으로 `main`, `develop` 브랜치와 `feat` 보조 브랜치를 운용했습니다.
- `main`, `develop`, `feat` 브랜치로 나누어 개발을 하였습니다.
    - `main` 브랜치는 배포 단계에서만 사용하는 브랜치입니다.
    - `develop` 브랜치는 개발 단계에서 git-flow의 main 역할을 하는 브랜치입니다.
    - `feat` 브랜치는 기능 단위로 독립적인 개발 환경을 위하여 사용하고 merge 후 각 브랜치를 삭제해주었습니다.

**🔵 Issue Convention**

- `[공통]` : 공통적으로 적용되는 경우
- `[어드민]` : 어드민에 필요한 기능을 구현하는 경우
- `[유저 관리]` : 유저 관리에 필요한 기능을 구현 하는 경우
- `[커뮤니티]` : 커뮤니티에 필요한 기능을 구현 하는 경우
- `[레시피]` : 레시피에 필요한 기능을 구현 하는 경우
- `[챌린지]` : 챌린지에 필요한 기능을 구현 하는 경우

**이슈 명 예시**

- [이슈 항목] 개발 내용
    - `ex) [공통] 홈화면 구현`
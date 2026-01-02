1. 깃 사용시 프로젝트 폴더를 최상위로 vscode에서 연다
2. ctrl + j (터미널 열기)
3. 깃시스템 설치 명령어 입력 -> git init
4. git config --global user.email beomedius@gmail.com
git config --global user.name ja1se
5. git bash에서 탈출은 q

---
GIT 시스템에서 3단계로 버전관리함
1. working-area: 작업중
  1. 언제 파일 변경이 될 지 몰라 기록하지 않는다.
  2. Untracked
2. stage-area : 저장상태
  1. 작업내역을 저장
  2. 명령어 : git add 파일명
  3. Added
ex) git add README.md
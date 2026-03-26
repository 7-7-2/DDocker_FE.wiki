# 🕸️ Branch Convention
                
## Branch 생성 규칙
- Dev branch를 기준으로 새 브랜치 생성
- Issue template에서 브랜치 생성 후 로컬에서 check-out후 사용

++ 1차 배포 이후 default 브랜치 변경 > **작업 시 dev update 후 Dev branch 기준으로 새 브런치 생성 후 사용** > dev로 push & merge

## Branch Naming
- feat/{issue-number(기능 분할 단위)}-{page}
- 브랜치명은 카멜 케이스로 작성
`ex)feat/31-mainPage`

## Pull request
- 지정해둔 PR template을 사용해 PR 생성
- Dev 브랜치로 병합할 경우 2인의 review 진행
- Dev 브랜치 병합 시 Rebase Merge로 병합 진행
- Dev 브랜치 병합 완료 후 git pull dev로 dev 브랜치 최신화 진행  
- 작업 브랜치에서 git rebase dev로 작업 브랜치 최신화 진행
- Dev > Main merge & release
## Branch Structure

```bash
main
├── backend
│   ├── backend/feature/issue-N-description
│   └── backend/bugfix/issue-N-description
└── frontend
    ├── frontend/feature/issue-N-description
    └── frontend/bugfix/issue-N-description
```
Main - Production ready code only - we never commit to it directly - it only receives merges from backend and frontend when fully tested.
backend - Integrated backend code that receives merges from backend feature branches via peer reviewed pull requests.
frontend - Integrated frontend code that receives merges from frontend feature branches via the same peer reviewed pull requests.
backend/feature/issue-N-description - Individual backend features - one branch per github issue
backend/bugfix/issue-N-description - Bug fixes that are found during testinng
frontend/feature/issue-N-description - Individual frontend features - one branch per github issue

**## Rules**
* Never commit directly to main - all work happens on feature branches so that incomplete/broken code never reaches shared integration branches
* Every feature branch must reference a github issue number
* Pull requests require one approval from another team member before merging to ensure code is reviewed before being integrated.
* Pull requests into main require all tests passing.

**## Branch Naming Convention**
The format is as follows: team/type/issue-N-short-description
* team: backend/frontend
* type: feature for a new functionality or bugfix for fixes
* issue-N: the github issue number this branch implements
* short-description: 2-4 words describing task

**## Commit Message Convention:**
The format is as follows: type: short description - closes #N
Types:
* feat - adding new function
* fix - fixing a bug
* test - adding or updating tests
* docs - readme, wiki or code comments
* refactor - restructuring code but not changing behaviour

e.g. feat: implement filter_water_data() — closes #9
The closes #N at the end automatically closes the linked GitHub issue when the PR is merged which will keep the project board up to date without manual effort.



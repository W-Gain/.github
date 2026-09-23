# Contributing to W-Gain projects

W-Gain은 사람과 AI 에이전트의 기여를 같은 품질 기준으로 검토합니다.

## Before starting

1. 대상 저장소의 `README.md`, `CONTRIBUTING.md`, `AGENTS.md`를 확인합니다.
2. 기존 Issue와 Pull Request에 같은 작업이 없는지 검색합니다.
3. 동작 변경은 먼저 Issue에 목적과 완료 조건을 적습니다.

## Branch and Pull Request

- 브랜치 이름은 `feat/<topic>`, `fix/<topic>`, `docs/<topic>`, `agent/<issue>-<topic>` 형식을 권장합니다.
- 한 Pull Request에는 하나의 목적만 담습니다.
- Pull Request 제목은 아래 Commit convention과 같은 형식으로 작성합니다.
- 관련 Issue, 검증 결과, 위험 요소와 롤백 방법을 Pull Request에 기록합니다.
- 자동 검사가 통과하기 전에는 병합하지 않습니다.
- AI 에이전트가 실질적인 변경을 만들었다면 Pull Request에 사용 사실과 사람이 검토한 범위를 표시합니다.

## Commit convention

직접 작성하는 모든 커밋은 [Conventional Commits](https://www.conventionalcommits.org/) 형식을 사용합니다.

```text
<type>(<optional-scope>): <description>
```

- `type`은 필수이며 아래 목록에서 선택합니다.
- `scope`는 선택 사항입니다. 사용한다면 저장소의 기능·도메인·도구 이름을 소문자 kebab-case로 작성합니다.
- `description`은 변경 결과를 한 줄로 구체적으로 작성합니다. 마침표를 붙이지 않고 `update`, `fix`, `add`처럼 명령형 동사를 사용합니다.
- 설명은 한국어 또는 영어로 작성할 수 있지만 한 커밋 안에서 두 언어를 불필요하게 섞지 않습니다.
- 하나의 커밋에는 하나의 논리적 변경만 담습니다.

| Type | 사용 범위 |
| --- | --- |
| `feat` | 사용자 또는 호출자가 사용할 수 있는 기능 추가 |
| `fix` | 의도와 다른 동작이나 결함 수정 |
| `refactor` | 외부 동작을 바꾸지 않는 코드 구조 개선 |
| `perf` | 성능 개선 |
| `test` | 테스트 추가·수정 |
| `docs` | 문서만 변경 |
| `style` | 코드 포맷 또는 동작을 바꾸지 않는 표현·스타일 변경 |
| `build` | 빌드 도구, 패키지, 산출물 구성 변경 |
| `ci` | CI/CD 워크플로 변경 |
| `chore` | 위 분류에 포함되지 않는 저장소 유지보수 |
| `revert` | 기존 커밋 되돌리기 |

호환성을 깨는 변경은 type 또는 scope 뒤에 `!`를 붙이고 본문에 `BREAKING CHANGE:`를 작성합니다.

```text
feat(auth): add session status adapter
fix(profile): preserve the selected image on retry
docs: define commit and merge conventions
feat(api)!: replace the topic response contract
```

`update`, `changes`, `work`, `WIP`처럼 변경 목적을 알 수 없는 설명은 공유 브랜치에 남기지 않습니다. 임시 커밋이 필요하면 Pull Request 병합 전에 정리합니다.

### Merge convention

- 기본 병합 방식은 **Merge commit**입니다. Pull Request의 개별 커밋과 병합 지점을 모두 기록합니다.
- 브랜치의 각 커밋과 Pull Request 제목은 위 Commit convention을 따릅니다.
- 병합 커밋 제목은 Pull Request 제목에 번호를 붙인 `<type>(<optional-scope>): <description> (#<number>)` 형식으로 직접 지정합니다. 예: `feat(auth): add session status check (#123)`.
- GitHub 기본 제목인 `Merge pull request #123 ...`를 그대로 사용하지 않습니다. CLI에서는 `gh pr merge 123 --merge --subject "feat(auth): add session status check (#123)"`처럼 제목을 지정할 수 있습니다.
- Squash merge나 Rebase merge가 필요한 경우에는 Pull Request에 이유를 적고 해당 방식의 최종 커밋 제목도 규칙에 맞춥니다.
- 병합 전에 자동 검사, 브랜치 커밋 제목, Pull Request 제목과 최종 병합 커밋 제목을 확인합니다.
- 기존 병합 이력은 다시 쓰지 않으며 이 규칙은 새 Pull Request부터 적용합니다.

## Quality and safety

- 저장소별 테스트와 정적 검사를 실행합니다.
- Secret, 토큰, 개인 서버 주소, 운영 데이터는 커밋하지 않습니다.
- 새 의존성은 필요성과 유지보수 상태를 확인합니다.
- 데이터 마이그레이션과 배포 변경은 복구 절차를 함께 준비합니다.

## Conduct

명확하고 존중하는 방식으로 의견을 교환하고, 사람이나 도구가 아니라 코드와 근거를 중심으로 리뷰합니다.

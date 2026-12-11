# AGENTS.md

이 저장소에서 일하는 AI 에이전트(Claude Code, Codex, opencode 등)를 위한 작업 지침입니다.
사용자와 대화할 때는 한국어로, 결론부터 쉬운 말로 답합니다.

---

## 1. 이 저장소는 무엇인가

백엔드 개발자 취업 준비용 **오픈소스 기여 포트폴리오**입니다.
Java/Spring 생태계 오픈소스에 기여한 과정과 결과를 면접관이 읽을 수 있는 문서로 남깁니다.

- GitHub: [answndud/opensource-contribution-journey](https://github.com/answndud/opensource-contribution-journey)
- 핵심 메시지: PR 개수보다 "문제를 어떻게 정의하고, 범위를 얼마나 작게 잡고, 무엇으로 검증했는가"
- 이 저장소에는 애플리케이션 코드가 없습니다. 산출물은 Markdown 문서와 보조 스크립트입니다.
- 실제 기여 코드는 외부 저장소(포크)에서 작성하고, 이 저장소에는 기록만 남깁니다.

### 공개 범위 (가장 중요)

| 위치 | 공개 여부 | 내용 |
| ---- | --------- | ---- |
| `README.md`, `docs/` | 공개 (git 추적) | 대표 기여 요약, case study, 면접 답변, 교훈 |
| `portfolio/` | **로컬 전용** (`.gitignore`) | 전체 PR 트래킹, 상세 기록, 회고, 학습 일지 |
| 외부 저장소 작업 공간 | 로컬 전용 | 포크 clone. 이 저장소 밖에 둡니다 (5장 참고) |

- `portfolio/`의 내용을 공개 문서로 옮길 때는 대표 사례만 골라 다시 씁니다. 그대로 복사하지 않습니다.
- 공개 문서는 "설명할 가치가 있는 대표 사례 중심"입니다. 종료된 PR은 [교훈 문서](docs/lessons/rejected-and-closed-prs.md)에서만 다룹니다.

---

## 2. 디렉터리 구조

```text
/
├── README.md                      # 공개 첫 화면: 대표 기여 요약
├── AGENTS.md                      # 이 파일 (에이전트 작업 지침)
├── CLAUDE.md                      # AGENTS.md를 불러오는 한 줄 파일
├── docs/
│   ├── case-studies/              # 대표 PR별 상세 사례 (공개)
│   ├── portfolio/                 # 포트폴리오 요약, 면접용 대표 답변 (공개)
│   ├── lessons/                   # 거절·종료 PR 교훈 + Readiness Checklist (공개)
│   ├── guides/                    # 초창기 기여 입문 가이드, 로컬 설정
│   └── archive/                   # 초창기 계획·플레이북 (갱신하지 않음)
├── portfolio/                     # 로컬 전용 (gitignore)
│   ├── 기여-활동/
│   │   ├── 기여-활동-트래킹.md     # 대시보드: 현재 상태·대기 PR·다음 액션 (진실의 원천)
│   │   ├── 기여-상세-기록.md       # PR별 상세 아카이브
│   │   ├── 오픈소스-프로젝트-분류.md # 후보 프로젝트 카테고리
│   │   └── 스테판-니콜-리뷰-분석.md  # Spring Boot 리뷰 스타일 분석
│   ├── 회고/  학습-일지/  면접-준비/  디버깅-로그/  프로젝트-선정/
├── scripts/
│   ├── pr-status-snapshot.sh      # PR 상태 일괄 조회 (현역)
│   └── *issue-16x*, *-contribution.sh  # 첫 기여 시절 자동화 (레거시, 사용하지 않음)
└── .github/workflows/docs-validation.yml  # PR/main push 시 markdown 검증
```

---

## 3. 명령어

```bash
# 의존성 설치 (최초 1회)
$ npm ci

# 공개 문서 검증 (커밋 전 필수)
$ npm run validate        # lint:md + lint:links

# 개별 검사
$ npm run lint:md
$ npm run lint:links

# PR 상태 스냅샷 (gh, jq, rg 필요)
$ ./scripts/pr-status-snapshot.sh portfolio/기여-활동/기여-활동-트래킹.md > /tmp/pr-snapshot.md
```

- `npm run snapshot:prs`는 `README.md`에 있는 PR만 봅니다. 전체 현황은 위처럼 트래킹 문서를 인자로 넘깁니다.
- lint 스크립트는 `node_modules/`, `portfolio/`를 검사에서 제외합니다.

---

## 4. 작업을 재개할 때 (오랜만에 열었을 때)

작업이 몇 주 이상 멈췄다면 새 이슈를 찾기 전에 아래 순서로 현황부터 맞춥니다.

1. `git status`, `git log`로 커밋되지 않은 변경과 열려 있는 브랜치를 확인합니다.
2. PR 스냅샷을 돌려 트래킹 문서와 실제 상태를 비교합니다.
3. 상태가 바뀐 PR은 각 PR의 최근 코멘트를 직접 읽고 **이유**까지 파악합니다.
   - 단순히 "closed"가 아니라 maintainer가 직접 고쳤는지, 범위 부족인지, 방향 거절인지 구분합니다.
4. `status: waiting-for-reporter` 라벨이나 maintainer의 수정 요청이 있는 PR이 있으면 가장 먼저 사용자에게 알립니다.
5. 6장의 문서 동기화 규칙대로 트래킹 문서 → 상세 기록 → 공개 문서 순으로 반영합니다.
6. `gh search prs --author answndud`로 이 저장소에 기록되지 않은 외부 PR이 있는지 확인합니다.

---

## 5. 새 기여 워크플로

### 5-1. 후보 탐색

- 우선순위: 이미 머지 경험이 있는 저장소(Spring Boot, Spring Guides, Apache Iceberg) > 같은 생태계의 활발한 저장소.
- 라벨 기준 예시: `status: ideal-for-contribution`, `good first issue`, `help wanted`, `status: first-timers-only`.
- 후보는 `portfolio/기여-활동/오픈소스-프로젝트-분류.md`를 참고하되, 프로젝트 활동성(최근 머지, maintainer 응답 속도)을 새로 확인합니다.

### 5-2. Readiness Gate (구현 전 필수)

아래를 **모두** 통과해야 clone과 구현을 시작합니다. 판단 결과는 트래킹 문서의 "신규 이슈 진행 보드"에 먼저 기록합니다.

| 단계 | 확인할 것 | 통과 기준 | 막히면 |
| ---- | --------- | --------- | ------ |
| 1. 상태 | 이슈가 open인가 | open이고 최근 논의가 수정 방향과 충돌하지 않음 | 작업하지 않음 |
| 2. 소유권 | assignee가 있는가 | 없음, 또는 maintainer가 외부 기여를 명시적으로 허용 | PR을 열지 않음 |
| 3. triage | maintainer가 문제를 인정했는가 | 확인 라벨 또는 maintainer 확인 댓글 | contribution welcome 여부를 짧게 1회 묻고 대기 |
| 4. 중복 | 같은 문제의 open PR이 있는가 | 없음 | 새 PR을 만들지 않음 |
| 5. 범위 | 이슈가 말하는 **실제 시나리오**를 다 덮는가 | 이슈 본문·재현 조건과 변경이 1:1로 대응 | 범위를 다시 정의하거나 질문 |
| 6. 검증 | 무엇으로 검증하는가 | targeted test + 저장소 전체 빌드 명령이 명확함 | 테스트 경계부터 정리 |
| 7. 민감 영역 | security, 스펙 해석, core 동작 변경인가 | 아니거나 maintainer 명시적 승인 있음 | 구현보다 논의 먼저 |

- Spring Security, 인증·인가, 암호화, 프로토콜/스펙 해석, 프레임워크 핵심 동작 변경은 항상 discussion-first입니다.
- 의존성 버전 혼용(예: Jackson 2/3 동시 지원)처럼 프로젝트 방향과 얽힌 변경은 먼저 묻습니다.
- 고치려는 줄은 `git log -L` 또는 `git blame`으로 이력을 먼저 봅니다. 최근 커밋이 일부러 바꾼 줄을 되돌리면 회귀가 됩니다 (`spring-batch#5318`).
- maintainer가 방향을 허용한 이슈라도, 같은 패턴이 반복되는 다른 대상이 있는지 찾아보고 범위를 PR 본문에서 묻습니다 (`spring-data-redis#3361`).

### 5-3. 작업 공간

- 외부 저장소는 **이 저장소 밖**에 clone합니다. 권장 경로: `~/project/oss-workspaces/<owner>-<repo>/`
  - 이 저장소 안에 두면 `npm run lint:md`가 외부 저장소의 Markdown까지 검사합니다.
- 큰 저장소는 `--depth 1` 또는 `--filter=blob:none`으로 얕게 clone합니다.
- 브랜치는 해당 프로젝트의 기여 가이드(CONTRIBUTING.md)를 따릅니다. 없으면 `gh-<이슈번호>` 또는 `fix/<설명>-<이슈번호>`.
- Spring 프로젝트는 DCO(`Signed-off-by`)가 필요한 경우가 많습니다. 커밋 전에 CONTRIBUTING.md를 확인합니다.

### 5-4. 구현과 검증

- 기존 코드 패턴 안에서 가장 작은 변경으로 해결합니다. 공통 로직보다 해당 모듈 안에서 해결할 수 있는지 먼저 봅니다.
- PR 전에 **targeted test와 저장소 전체 빌드를 모두** 돌립니다. 로컬 JDK 버전 등으로 못 돌리면 PR 본문에 이유를 적습니다.
- public API는 바로 삭제하지 않고 deprecated 경로를 둡니다.

### 5-5. 외부에 무언가를 올리기 전 (사용자 확인 필수)

다음은 모두 사용자의 공개 GitHub 계정으로 남는 행동입니다. **에이전트가 임의로 실행하지 않고, 본문을 보여준 뒤 사용자 승인을 받습니다.**

- 이슈·PR 코멘트 작성, PR 생성, follow-up ping, PR 닫기
- 외부 저장소로의 push

### 5-6. 열린 PR 운영

| 상황 | 할 일 |
| ---- | ----- |
| maintainer가 수정 요청 / `waiting-for-reporter` | **1주 안에** 대응. 못 하면 상황을 짧게 알리는 코멘트 |
| 2주 이상 무응답, triage된 이슈 | follow-up 1회까지만 |
| triage 전에 연 PR | 추가 ping 금지. maintainer 판단만 기다림 |
| 1~2개월 무응답 | 수동 모니터링으로 전환, 시간 투자 중단 |

---

## 6. 문서 동기화 규칙

기여 상태가 바뀌면 같은 턴 안에 아래 순서로 반영합니다.

| 이벤트 | `기여-활동-트래킹.md` | `기여-상세-기록.md` | 공개 문서 |
| ------ | --------------------- | ------------------- | --------- |
| 이슈 선점 / 질문 댓글 | 신규 이슈 보드에 추가 | 항목 준비 | - |
| PR 생성 | 요약 수치, 운영 보드, 변경 로그 | PR 항목 작성 (what/why/how, 테스트) | 대표 사례 후보면 검토 |
| 리뷰·피드백 | 상태, 다음 액션, 변경 로그 | 피드백과 대응 기록 | - |
| 머지 | 머지 버킷으로 이동 | 결과, 교훈, 면접용 한 줄 요약 | `README.md`, `docs/portfolio/`, 필요시 case study |
| 종료·거절 | 종료 버킷으로 이동 | 종료 이유, 교훈 | 대표 사례였다면 상태 수정, 교훈 문서 검토 |

- 트래킹 문서가 상태의 진실의 원천입니다. 공개 문서 수치는 여기서 가져옵니다.
- 공개 문서를 고치면 파일 하단의 `_마지막 업데이트: YYYY-MM-DD_`를 갱신합니다.
- PR이 프로세스 문제(중복, assign된 이슈, triage 전, 잘못된 저장소)로 닫히면, 비슷한 이슈를 다시 시도하기 전에 회고를 쓰고 이 파일의 Readiness Gate를 보강합니다.

### 작업 공간 정리

- 머지·종료된 PR의 로컬 작업 공간은 문서 반영 후 삭제합니다.
- 아직 열린 PR이면 저장소는 남기고 `build/`, `target/`, `.gradle/`, `node_modules/` 같은 산출물만 지웁니다.
- `git worktree`로 만든 작업 공간은 `git worktree remove`로 먼저 정리합니다.

---

## 7. 이 저장소의 작성 규칙

### 문서 스타일

- 한국어 합니다/습니다체. 문단은 5줄 이내.
- 제목 계층: `#` 문서 제목, `##` 절, `###` 소절.
- 비교·현황은 표로, 순서 있는 절차는 번호 목록으로.
- 코드 블록에는 언어를 적습니다 (`bash`, `java`, `text`).
- 링크는 `[설명](url)` 형식. 본문에 URL을 그대로 쓰지 않습니다.
- 공개 문서의 PR 표기는 `저장소#번호` 형식으로 통일합니다 (예: `spring-boot#49582`).
- 이모지는 상태 표시에만 절제해서 씁니다: ✅ 머지, ⏳ 대기, ⚪ 종료, ⚠️ 주의, 💡 팁.

### 커밋

- 현재 브랜치에 커밋합니다. 사용자가 요청하지 않으면 브랜치나 worktree를 만들지 않습니다.
- 커밋 전에 `npm run validate`를 통과시킵니다.
- 메시지 형식:

```text
docs(<범위>): <무엇을 바꿨는지>

<왜 바꿨는지>
```

- 범위 예시: `readme`, `agents`, `case-study`, `lessons`, `portfolio`, `scripts`.
- `portfolio/`는 gitignore 대상이라 커밋되지 않는 것이 정상입니다.

---

## 8. 하지 말 것

- 사용자 확인 없이 외부 저장소에 코멘트·PR·push 하기
- Readiness Gate를 건너뛰고 구현부터 시작하기
- assign된 이슈, triage 전 이슈에 PR 열기
- 공개 문서에 전체 시도 횟수를 부풀리거나, 리뷰 대기·종료 상태를 머지처럼 쓰기
- `portfolio/`의 개인 기록을 공개 문서에 그대로 복사하기
- 이 저장소 안에 외부 저장소를 clone하기
- 레거시 스크립트(`scripts/issue-16x-*`, `start-contribution.sh` 등)를 새 작업에 재사용하기

---

## 9. 참고 문서

- [거절·종료된 PR에서 배운 점](docs/lessons/rejected-and-closed-prs.md): Readiness Checklist의 근거
- [백엔드 오픈소스 포트폴리오 요약](docs/portfolio/backend-open-source-portfolio.md)
- [대표 사례 목록](docs/case-studies/README.md)
- [오픈소스 기여 가이드](docs/guides/open-source-contribution-guide.md): 포크, upstream, 빌드 기본기

---

_마지막 업데이트: 2026-12-11_

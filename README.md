# exp-based-repo-harness

**exp↔메인 분리 하네스**의 운영 문서(플레이북)와, 그 하네스를 레포에 깔아주는
**`exp-harness-init` 스킬**을 담은 레포.

> 새 아이디어는 전부 `exp/<slug>/` 에서 시작한다. 메인 구역에는 **검증돼 살아남은 것만**
> 졸업해서 들어온다. 모든 실험은 결론(`result.md`)을 남기고, `exp/README.md` 인덱스
> 한 줄로 추적된다.

실험 구역(`exp/`)과 메인 구역의 **기준이 다르다**는 게 핵심이다 — `exp/`는 "빨리 답을
얻었나", 메인은 "오래 신뢰할 수 있나". 둘을 섞으면 둘 다 망가진다. 자세한 운영 방식은
[플레이북](skills/exp-harness-init/assets/harness-playbook.md)이 단일 소스다.

## 무엇이 들어있나

```
skills/exp-harness-init/
├─ SKILL.md                         # 스킬 본체: §10 초기화 워크플로
│                                   #   (greenfield / retrofit / 기존 하네스 공존 분기)
├─ assets/
│  ├─ harness-playbook.md           # 플레이북 (단일 소스)
│  ├─ CLAUDE.md.tmpl                # 작업규칙 파일 골격
│  ├─ exp-README.md                 # exp/ 인덱스 헤더
│  └─ templates/{spec,result}.md    # 실험 spec / result 템플릿
└─ evals/evals.json                 # 스킬 검증용 테스트 케이스
```

> 배포용 패키지 `exp-harness-init.skill` 은 소스에서 재생성 가능한 빌드 산출물이라
> git 추적하지 않는다(`.gitignore`).

## `exp-harness-init` 스킬

대상 레포에 하네스를 깔아준다. 동작:

1. **레포 상태 감지** — greenfield / clean retrofit / 기존 하네스 공존 중 분기
2. **§10 인터뷰** — 레포 목적·메인 구역 형태·툴체인·git 규칙·커밋 금지 자산을 물어본다
3. **고정 항목 생성** — `exp/`+인덱스, `docs/templates/`, `CLAUDE.md`/`AGENTS.md`, 플레이북 복사
4. **안전 규칙** — 기존 파일을 덮어쓰지 않고, 흩어진 실험은 *제안만* 하며 승인 없이 옮기지 않는다

### 설치

가장 간단한 방법은 [`npx skills`](https://github.com/vercel-labs/skills) 로 이 레포에서
바로 받는 것이다. CLI가 레포의 `skills/` 디렉토리를 자동 탐색한다:

```bash
# 모든 프로젝트에서 쓰도록 전역 설치 (~/.claude/skills/)
npx skills add malfo-y/exp-harness-init -g -a claude-code

# 현재 프로젝트에만 설치 (.claude/skills/)
npx skills add malfo-y/exp-harness-init -a claude-code
```

> `-g` 전역, `-a claude-code` 대상 에이전트 지정. 확인 프롬프트를 건너뛰려면 `-y` 를 붙인다.
> 설치된 스킬은 `npx skills list`, 갱신은 `npx skills update`.

수동으로 설치하려면 이 레포의 `skills/exp-harness-init/` 를 `~/.claude/skills/` 아래에
그대로 두면 된다.

### 사용

설치 후 대상 레포에서 자연어로 호출한다:

```
이 레포에 exp 하네스 깔아줘
```

### 패키지 재생성

배포용 `.skill` 파일이 필요하면 skill-creator 의 `package_skill` 로 다시 뽑는다:

```bash
python -m scripts.package_skill <repo>/skills/exp-harness-init
```

## 검증

스킬은 3 케이스(greenfield / 기존 SDD 하네스 공존 retrofit / 흩어진 실험 retrofit) ×
N=3 반복으로 평가했다. 플레이북이 디스크에 없는 **clean baseline** 기준:

| | 통과율 | 비고 |
|---|---|---|
| **스킬 적용** | **100% ± 0.0** | 9개 런 전부 만점, 분산 0 |
| clean baseline | 63.6% ± 16.2 | 레이아웃 제각각, 흩어진 실험을 승인 없이 이동 |

스킬의 가치는 *지식*이 아니라 **일관되고 안전한 절차** — 기존 설정을 안 깨고, 파일을
말없이 옮기지 않는다.

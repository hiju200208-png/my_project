# AI Learning Project Coach

대학생·부트캠프 학습자가 프로젝트를 진행하면서 스스로 학습 목표를 세우고, 막히는 지점에서 **답이 아닌 힌트**를 받고, 자신의 성장을 포트폴리오로 정리하도록 돕는 AI 프로젝트 학습 코치.

> 교육공학 관점에서 학습 과정의 구조를 설계하고, AI는 그 구조를 지원하는 역할로 제한한다.

## 진행 방식: Design Thinking → 구현 → 검증 → 배포

| 단계 | 폴더 | 시기 | 완료 기준 |
|---|---|---|---|
| 1. 공감 (Empathize) | [docs/01-empathize](docs/01-empathize) | 2026.11~12 | 벤치마킹 카드 6개+, 비교표, Gap 5개, 인터뷰 10명+ |
| 2. 정의 (Define) | [docs/02-define](docs/02-define) | 2026.12 | Persona, Journey Map, Problem Statement |
| 3. 아이디어 (Ideate) | [docs/03-ideate](docs/03-ideate) | 2026.12 | 핵심 가설, MVP 기능 4~6개 |
| 4. 프로토타입 (Prototype) | [docs/04-prototype](docs/04-prototype) | 2026.12 | Figma 화면 흐름 + 3~5명 프로토타입 테스트 |
| 5. 구현 (Build) | [docs/05-build](docs/05-build), [app](app) | 2027.01~02 | 핵심 기능이 실제로 동작 |
| 6. 테스트 (Test) | [docs/06-test](docs/06-test) | 2027.03 | 실사용자 10~20명 로그 + 설문 |
| 7. 배포 (Deploy) | [docs/07-deploy](docs/07-deploy) | 2026.12 연습 / 2027.03 | 공개 URL, 재현 가능한 배포 절차 |
| 8. 개선 (Iterate) | [docs/08-iterate](docs/08-iterate) | 2027.04 | 테스트 근거로 1회 이상 개선 |
| 정리 | [portfolio](portfolio) | 2027.05 | Case Study, 데모 영상 |

## 폴더 구조

```
docs/
  01-empathize/
    benchmarking/   _template.md, 서비스별 카드 6개, comparison.md
    interviews/     _guide.md, _template.md, synthesis.md
  02-define/        persona.md, journey-map.md, problem-statement.md
  03-ideate/        ideas.md, mvp-scope.md
  04-prototype/     README.md (Figma 링크, 화면 흐름, 프로토타입 테스트)
  05-build/         architecture.md, dev-log.md
  06-test/          test-plan.md, results/
  07-deploy/        deploy-notes.md
  08-iterate/       improvements.md
portfolio/          case-study.md
app/                Django 코드 (12월부터)
```

## AI 사용 원칙
- AI가 코드를 생성해도 핵심 함수·SQL·데이터 흐름은 직접 설명할 수 있어야 한다.
- 오류가 나면 바로 재생성하지 않고 **로그 → 원인 가설 → 수정 → 검증** 순서로 [dev-log](docs/05-build/dev-log.md)에 기록한다.
- AI를 어디에 썼고 내가 무엇을 판단했는지 구분해서 남긴다.

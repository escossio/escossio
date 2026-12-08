# CodeQL passed, but the pull request was still blocked

Date: 2026-12-08. Repository: [RouteBrain](https://github.com/escossio/routebrain). Scope: [documentation PR #4](https://github.com/escossio/routebrain/pull/4), one new AGENTS.md; no application-code or workflow-file changes.

## English

The required CodeQL check was missing because the existing workflow was `disabled_inactivity`. A separate green `github-advanced-security` check came from an AI findings workflow and did not replace the required `Analyze (python)` context.

Re-enabling CodeQL and manually dispatching it on the exact PR head produced a [successful analysis](https://github.com/escossio/routebrain/actions/runs/48114409828). The PR nevertheless remained blocked. The initial assumption that this success would satisfy the gate was incorrect: GitHub documents that job checks from `workflow_dispatch` do not fulfill required status checks in a PR branch ruleset, even when the head SHA matches [1].

The existing YAML already supported `pull_request`, including its default `reopened` activity [2]. Closing and immediately reopening the same PR generated eligible runs without changing the commit or ruleset. The following passed:

- [Quality Gate](https://github.com/escossio/routebrain/actions/runs/48115167533): offline tests and public-export/documentation guard.
- [CodeQL](https://github.com/escossio/routebrain/actions/runs/48115167283): `Analyze (python)`.
- [Dependency Review](https://github.com/escossio/routebrain/actions/runs/48115167271).

The PR became `clean` and was merged normally at **14:13:03 America/Fortaleza / 17:13:03 UTC**, anchored to the reviewed head. Main commit: `eb160cb82cc94530802b82a7c32e7149da07a34c`. [CodeQL](https://github.com/escossio/routebrain/actions/runs/48115571061) and [Quality Gate](https://github.com/escossio/routebrain/actions/runs/48115571136) also passed on the resulting push. The four required checks and branch protection were preserved.

Reusable lesson: verify the exact check name, integration, head and triggering event. A green badge from a different workflow or an ineligible event is not the required evidence. Reopening is appropriate only after confirming the repository's event configuration and considering its side effects; this case is not blanket authorization to manipulate PRs or protections.

## Português do Brasil

O CodeQL obrigatório não executava porque seu workflow existente estava `disabled_inactivity`. O check verde `github-advanced-security` vinha de outro workflow, de AI findings, e não substituía o contexto exigido `Analyze (python)`.

Reativar o workflow e dispará-lo manualmente no head correto produziu uma análise aprovada, mas o PR continuou bloqueado. A inferência inicial de que esse resultado bastaria foi corrigida: o GitHub documenta que checks de jobs iniciados por `workflow_dispatch` não atendem aos checks obrigatórios do ruleset de um PR, mesmo com SHA correspondente [1].

O YAML existente já escutava `pull_request`, cujo comportamento padrão inclui `reopened` [2]. Fechar e reabrir imediatamente o mesmo PR disparou as execuções apropriadas, preservando commit e regras. Quality Gate, CodeQL e Dependency Review aprovaram os quatro checks exigidos. Os links acima identificam as execuções reais.

O PR passou ao estado `clean` e foi integrado pelo procedimento normal às **14h13:03 de Fortaleza / 17:13:03 UTC**. O AGENTS.md em main permaneceu idêntico ao arquivo revisado. CodeQL e Quality Gate também passaram no push do commit integrado. Não houve mudança de código da aplicação, arquivo de workflow, proteção ou deploy.

Procedimento reutilizável: conferir nome exato, integração, SHA e evento do check. Um resultado verde de outro workflow ou de evento inelegível não é a evidência exigida. A reabertura depende dos gatilhos e efeitos do repositório; este relato não autoriza alterações indiscriminadas em PRs ou proteções.

## Primary references / Referências primárias

1. [GitHub: troubleshooting required status checks — checks from some workflow jobs are not evaluated](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks).
2. [GitHub: events that trigger workflows — pull_request](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request).

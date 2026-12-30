# CLAUDE.md — axiomgo-erp-tryton

Use as regras e contratos locais existentes. Este documento adiciona somente a governança comum de planejamento.

## Planejamento obrigatório e continuidade (governança compartilhada v1.1)

- Na abertura, invoque `using-superpowers` conforme a regra existente, depois a skill `planejar-demanda`. Se a skill exigida não estiver disponível, registre a ausência e não finja que foi executada. Use as skills locais/especializadas adequadas à fase e preserve o Tech-Lead.
- Toda demanda começa por dimensionar objetivo, escopo, risco, complexidade e dependências. Antes de editar código, carregue a skill local `planejar-demanda` (`.claude/skills/planejar-demanda/SKILL.md`); se a ferramenta de skills não estiver disponível, leia esse arquivo diretamente. Não depende de outra conta, máquina, clone do Motor ou prompt manual.
- Mudança simples: plano curto com aceite e teste. Demanda média, complexa ou longa: EAP, fases, dependências, DoD por fase e global, responsável, testes e orçamento; mostre o plano antes da implementação e atualize a lista de tarefas. Só aguarde aprovação em pontos já exigidos pela governança vigente.
- Orçamento padrão de contexto: 500 mil tokens, com até 400 mil para a execução (incluindo contexto inicial) e 100 mil reservados (20%). Se o limite efetivo for menor, planeje até 80% dele e preserve 20%. Reavalie antes/depois de cada fase; não confunda contexto ocupado com tokens acumulados/faturados. Se não couber, refatie ou retome com checkpoint persistido, sem perder o objetivo.
- Mantenha uma única fonte de estado por demanda versionável no repositório responsável, com referências no Brain e nos repos dependentes; nunca dependa da memória exclusiva de uma conta. Atualize ao fechar cada fase e antes de compactar ou trocar de sessão.
- Segurança desde o desenho: todo DoD aplica o checklist local de [segurança de desenvolvimento](.claude/skills/planejar-demanda/referencias/seguranca.md). Toda migration é revisada para RLS; tabelas de tenant exigem RLS, políticas e testes positivos/negativos na mesma entrega. Sem liberar acesso, alterar portões ou adiar controles obrigatórios.
- Ao concluir, confronte o DoD com evidência real (vermelho→verde em bug, revisão, regressão e E2E aplicável), identifique separadamente local, CI, merge, deploy e versão servida. Preserve regras de domínio, permissões, segurança, testes e promoção existentes. Esta seção não autoriza ações adicionais.
### Compact Instructions
Preserve objetivo, ID/caminho do plano, fase e checklist, decisões/restrições, referências Git e evidências, bloqueios e próxima ação. Reabra o plano persistido após compactação/retomada; não carregue logs nem arquivos inteiros desnecessariamente.


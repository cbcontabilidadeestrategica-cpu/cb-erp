# CB Hub — contexto para Claude Code

## O que é este projeto
CB Hub é o ERP interno da CB Contabilidade Estratégica: CRM de leads/clientes, tarefas/demandas, obrigações fiscais. É um app **single-file** (`index.html`, JavaScript puro, sem build, sem framework) hospedado como site estático em **Netlify + GitHub Pages**. O backend é **Supabase** (Postgres + autenticação + Realtime), projeto ref `sltqsiudggetsgqxodjq`.

Não confundir com o scaffold React/Vite em `src/` (`App.jsx`, `Login.jsx`, etc.) — esse código está **desatualizado e não é o que está em produção** (último commit relevante em 2026-10, só um rebrand de string). O `README.md` do repositório também descreve esse scaffold (deploy via Vercel) e está desatualizado nesse ponto: o deploy real é Netlify + GitHub Pages, não Vercel.

## Objetivo estratégico maior
O CRM não é o produto final — é infraestrutura de apoio. O objetivo declarado do projeto é transformar agentes/skills do Claude em **funcionários digitais** capazes de executar trabalho real da empresa (comercial, fiscal, financeiro, operacional) de ponta a ponta, com autonomia controlada, ferramentas definidas, aprovação humana quando necessário e rastreabilidade. Ver [`funcionarios-digitais/README.md`](funcionarios-digitais/README.md) para o padrão e o que já existe.

## Regras operacionais (como trabalhar neste repositório)
Estas regras foram validadas ao longo de várias sessões de correção de bugs reais de concorrência no CRM — seguir sem exceção, a menos que o usuário autorize explicitamente o contrário para uma tarefa específica:

1. **Investigação antes de implementação.** Diagnosticar e propor (com trade-offs explícitos) antes de qualquer edição. Esperar autorização explícita antes de editar.
2. **Menor diff possível.** Nunca expandir o escopo da tarefa pedida.
3. **Testes só com mock, zero chamada real**, antes de qualquer escrita real no Supabase. Bloquear `fetch` para `*.supabase.co`/`*.supabase.in` durante testes e confirmar via inspeção de rede que nada saiu.
4. **Diff completo e literal** apresentado antes de qualquer commit — nunca resumir ou abreviar um diff grande; se precisar dividir em partes, usar offsets de arquivo exatos, nunca colar manualmente por partes (risco de erro de transcrição já ocorreu uma vez nesta base).
5. **Autorização separada e explícita** para cada etapa sensível: editar código, executar SQL/migração no Supabase, commit, push, deploy. Uma autorização não vale para a etapa seguinte.
6. **Nunca promover um timeout/resultado não confirmado a "sucesso".** Princípio já validado nas correções de concorrência de leads (`persistLeadCamposEscalares`, `resolveCampoAposTimeout`) — se a confirmação não chegou, o estado é "indefinido", nunca "sucesso" nem "falha" por suposição.
7. **Nunca commitar/push/deploy sem `git status --short` limpo quanto ao esperado**, e sem confirmar que arquivos fora do escopo não foram tocados.

## Limites de segurança
**Estas regras são instruções comportamentais, seguidas pelo agente por acordo — não são controles técnicos de acesso nem mecanismos de enforcement.** Nada neste repositório impede tecnicamente que elas sejam violadas: não há `.claude/settings.json` com permissões restritas, nem policy de banco separando acesso de agente e de humano. A proteção real, hoje, depende inteiramente de o agente escolher segui-las. Implementar um controle técnico equivalente é uma decisão separada, não implícita nesta lista, e não deve ser presumida como já existente.

- **Nunca alterar** `.claude/launch.json`, `.netlify/`, `deploy.ps1` sem pedido explícito do usuário sobre esses arquivos especificamente.
- **Nunca executar SQL de escrita** (`INSERT`/`UPDATE`/`DELETE`/`ALTER`) no Supabase sem autorização explícita e separada.
- **Nunca expor credenciais, chaves ou tokens** em respostas, commits ou documentos.
- A migração de `public.cliente` para fonte única (nos mesmos moldes já feitos para `lead`) está **registrada como pausada** — não retomar sem pedido explícito.
- `checklist`/`reciprocidade` (campos jsonb do lead) usam deliberadamente o caminho antigo de persistência (upsert de linha inteira), diferente dos campos escalares — não migrar sem pedido explícito.

## Pendências conhecidas (não presumir concluídas)
Ver histórico de commits e a conversa ativa para o estado exato; resumo factual, sem inventar fases que não foram encontradas em nenhum documento do projeto:
- Correção de concorrência por campo escalar (UPDATE condicional em vez de upsert de linha inteira) implementada e testada, aguardando aprovação para commit.
- `public.cliente` ainda é só espelho de escrita — a tela de Clientes lê de `kv_store`, não da tabela relacional.
- Login por e-mail já teve incidente real em produção (provedor desativado no Supabase) — causa identificada e corrigida pelo lado da configuração, não do código.

# Guia das LLM-Tools

Este diretorio (`llm-tools`) e um catalogo de recursos para estender, orquestrar, persistir e otimizar agentes de IA coding. Esta dividido em cinco categorias: **harness**, **memory**, **skills**, **tools** e **cost**. Cada categoria resolve uma preocupacao diferente de um stack de agentes, mas funcionam melhor juntas.

## 1. harness — Frameworks de orquestracao e comportamento

Responsaveis por dizer *como* o agente pensa, decide e executa. Cada harness e uma metodologia ou framework, geralmente com agentes, skills e/ou comandos.

### 1.1 ECC (Everything Claude Code)

- Sistema operacional de agentes: 68 agentes, 284 skills, 94 comandos, workflows automatizados, memoria com hooks, AgentShield para seguranca.
- Suporta Claude Code, Cursor, Codex, Gemini, Zed, Antigravity, OpenCode, Windsurf, Cline, Copilot, Devin CLI e outros.
- **Quando usar:** como base quando voce precisa de um harness completo, com memoria, skills, guardrails e multiplos agentes especializados.

### 1.2 andrej-karpathy-skills

- Quatro principios de comportamento: *Think Before Coding*, *Simplicity First*, *Surgical Changes*, *Goal-Driven Execution*.
- Funciona como diretriz de comportamento em um `CLAUDE.md` ou regra de Cursor.
- **Quando usar:** combine com qualquer harness para evitar suposicoes erradas, overengineering e mudancas ortogonais desnecessarias.

### 1.3 gstack

- Workflow de engenharia virtual: 23 especialistas via slash commands, 8 power tools, sprint `Think -> Plan -> Build -> Review -> Test -> Ship -> Reflect`.
- Inclui browser headless Chromium, iOS QA com dispositivos reais e suporte a 10+ agentes de codigo.
- **Quando usar:** para simular uma equipe de engenharia completa dentro de uma unica sessao, com papeis e sprint.

### 1.4 ponytail

- Modo "dev senior preguicoso": YAGNI, reuso do codebase, stdlib, uma linha quando possivel.
- Comandos: `/ponytail`, `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`, `/ponytail-gain`, `/ponytail-help`.
- **Quando usar:** para cortar tokens de saida e evitar codigo desnecessario em qualquer harness.

### 1.5 superpowers

- Metodologia de desenvolvimento com skills compostiveis: brainstorming, worktrees, planos, subagentes, TDD, debugging, code review, verificacao.
- Suporta 15+ agentes.
- **Quando usar:** para estruturar o ciclo de vida completo de uma tarefa longa, do inicio ao merge.

---

## 2. memory — Persistencia e contexto

Sistemas que lembram entre sessoes, reduzem repeticoes e fornecem contexto cirurgico.

### 2.1 claude-mem

- Memoria persistente para Claude Code com resumos semanticos e busca hibrida (Chroma + SQLite FTS5).
- Cinco hooks de ciclo de vida: SessionStart, UserPromptSubmit, PostToolUse, Stop, SessionEnd.
- **Quando usar:** em sessoes de longa duracao para nao perder contexto entre `/clear` e reinicios.

### 2.2 codegraph

- Grafo de codigo com tree-sitter, 100% local, 40+ linguagens.
- MCP server com ferramenta `codegraph_explore` e auto-sync.
- **Quando usar:** para substituir leitura/grep e obter contexto estrutural do codigo.

### 2.3 graphify

- Converte codigo, docs, PDFs, imagens e videos em grafo de conhecimento consultavel.
- AST local e deteccao de comunidades (Leiden).
- **Quando usar:** para mapear dominio do projeto junto com `codegraph`.

### 2.4 planning-with-files

- Planejamento persistente via `task_plan.md`, `findings.md`, `progress.md`.
- Sobrevive a `/clear` e crashes; reinjeta o plano a cada turno.
- **Quando usar:** para manter um plano de tarefa ativo durante toda a sessao.

### 2.5 repomix

- Empacota repositorio inteiro em arquivo unico (XML, Markdown, JSON) para ingestao por IA.
- Git-aware, deteccao de secrets, suporte a repos remotos.
- **Quando usar:** para preparar a codebase para analise inicial ou para enviar a outro modelo.

---

## 3. skills — Bibliotecas de habilidades

Conjuntos de skills/plugins que ensinam o agente a executar tarefas especificas.

### 3.1 agents

- Marketplace de plugins agentic multi-harness: 94 plugins, 203 agentes, 175 skills, 109 comandos.
- Estrategia de modelos em camadas e integracao com memoria externa (Pensyve).
- **Quando usar:** para adicionar skills granulares (arquitetura, linguagens, infra, seguranca, dados, ML, docs) a um harness.

### 3.2 anthropics-skills

- Skills oficiais da Anthropic para Claude, com templates e especificacao de Agent Skills.
- Cobre Python, TypeScript, Go, Java, PHP, Ruby, C# e processamento de documentos.
- **Quando usar:** como referencia para criar skills proprias padronizadas.

### 3.3 awesome-claude-skills

- Lista curada de 1000+ skills e plugins Claude prontos para producao.
- Plugin `connect-apps` para integracao com 1000+ apps via Composio.
- **Quando usar:** para acelerar integracoes com servicos externos (Gmail, Slack, GitHub, Notion etc.).

### 3.4 claude-plugins-official

- Repositorio oficial de plugins Claude Code, com plugins internos e externos.
- Inclui plugins LSP para varias linguagens e plugins de estilo de saida.
- **Quando usar:** para instalar plugins validados via `/plugin install`.

### 3.5 ui-ux-pro-max-skill

- Banco de dados de estilos UI/UX, paletas, fontes e diretrizes.
- Gerador de design system com busca local BM25 + regex.
- **Quando usar:** para tarefas de frontend, design system e prototipacao visual.

---

## 4. tools — Ferramentas externas e MCPs

Conectores e ferramentas concretas que o agente invoca para agir fora do chat.

### 4.1 awesome-mcp-servers

- Diretorio com 4800+ servidores MCP (Model Context Protocol) categorizados.
- **Quando usar:** para descobrir qual MCP conectar ao agente (bancos, APIs, automacao etc.).

### 4.2 multica

- Plataforma de gerenciamento de tarefas onde agentes sao colegas de equipe: kanban, issues, rastreamento de custo por token.
- Integracoes com GitHub, GitLab, Slack, Lark, DingTalk.
- **Quando usar:** como hub de orquestracao de multiplos agentes em projetos reais.

### 4.3 playwright-mcp

- Servidor MCP de automacao de navegador via Playwright.
- Headless/headed, multiplos browsers, geracao de codigo, persistencia de perfil.
- **Quando usar:** para testes E2E, scraping e automacao web.

### 4.4 vibe-kanban

- Ferramenta kanban para planejamento com agentes de codigo.
- **Quando usar:** nao recomendado para projetos novos; o projeto esta em sunset. Prefira `multica`.

---

## 5. cost — Otimizacao, monitoramento e referencias

Recursos para reduzir custo e monitorar uso, alem de referencias sobre prompts e praticas.

### 5.1 caveman

- Plugin de compressao de tokens: respostas estilo "caverna" (lite/full/ultra/wenyan), proxy local, modo Pixel.
- **Quando usar:** para reduzir custos em sessoes com muita saida de texto.

### 5.2 claude-code-best-practice

- Melhores praticas, padroes e workflows para Claude Code.
- **Quando usar:** como guia para configurar skills, hooks, commands, MCP e subagentes corretamente.

### 5.3 claude-hud

- Statusline em tempo real para Claude Code: contexto, modelo, branch, ferramentas ativas, progresso, custo.
- **Quando usar:** para monitorar o consumo de contexto e evitar estouro de janela.

### 5.4 system-prompts-and-models-of-ai-tools

- Colecao de system prompts e configs de ferramentas de IA coding comerciais.
- **Quando usar:** para benchmark e inspiracao ao escrever prompts e tools.json proprios.

---

## Como usar em conjunto

### Stack por objetivo

**Projeto novo com equipe virtual**
- Harness: `gstack` ou `superpowers`
- Skills: `ui-ux-pro-max-skill` (design) + `awesome-claude-skills` (integracoes)
- Memory: `planning-with-files` + `repomix`
- Tools: `playwright-mcp` + servidores do `awesome-mcp-servers`
- Cost: `claude-hud` + `claude-code-best-practice`

**Refatoracao ou bug em codebase grande**
- Memory: `codegraph` + `graphify`
- Harness: `ponytail` (minimo) + `andrej-karpathy-skills` (cirurgico)
- Skills: `claude-plugins-official` para code-review
- Cost: `caveman` (corta tokens de saida)

**Sessao longa e colaborativa**
- Memory: `claude-mem` + `planning-with-files`
- Harness: `superpowers` (TDD, debugging, code review)
- Tools: `multica` para divisao de issues
- Cost: `claude-hud` para monitorar uso

### Fluxo de trabalho recomendado

1. Escolha o harness que define o comportamento geral do agente.
2. Ative a memoria adequada para manter contexto (`claude-mem`, `codegraph` ou `planning-with-files`).
3. Carregue skills que ensinem a tarefa especifica (`anthropics-skills`, `awesome-claude-skills`, `ui-ux-pro-max-skill`).
4. Conecte tools/MCPs para acoes externas (`playwright-mcp`, `awesome-mcp-servers`, `multica`).
5. Monitore e otimize com `cost` (`caveman`, `claude-hud`, `claude-code-best-practice`, `system-prompts...`).

### Principio geral

- O **harness** decide *como* o agente trabalha.
- A **memory** decide *o que lembrar*.
- As **skills** ensinam *o que fazer*.
- As **tools** permitem *agir fora do chat*.
- O **cost** cuida do *orcamento e da qualidade*.

Combinando essas camadas, voce monta um agente especializado, persistente, conectado e economico para cada tipo de tarefa.

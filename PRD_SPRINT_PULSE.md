# PRD — Spring Lens (MVP)

## 1. Visão do Produto

**Spring Lens** é um produto de *Engineering Intelligence* que se integra ao **Jira** para analisar a “vida real” dos tickets (descrição, comentários e histórico de mudanças) e gerar **relatórios e insights** sobre:

- **Saúde do escopo** (mudanças relevantes, requisitos surgindo durante execução, variação de esforço)
- **Retrabalho e instabilidade** (ping-pong, travamentos, reaberturas)
- **Qualidade de contexto/documentação** (clareza suficiente para execução)
- **Sentimento do time sobre a entrega** (agregado por sprint/período, com evidências)

O foco do MVP é apoiar o **Tech Lead** a melhorar qualidade de tickets e reduzir retrabalho, enquanto oferece para **Gestão (EM/PM)** uma visão consolidada (sem visão por pessoa).

---

## 2. Objetivo do MVP

Validar que:

1. Tech Leads conseguem identificar rapidamente **tickets problemáticos** (escopo instável, pouca clareza, retrabalho).
2. Relatórios do Spring Lens ajudam a **melhorar a disciplina de refinamento e execução**.
3. A análise de sentimento agregada (com evidências) gera **visibilidade útil** sobre o clima de entrega.

---

## 3. Público-alvo e Papéis

### Usuário primário
- **Tech Lead**
  - Quer melhorar **qualidade de tickets**, reduzir **retrabalho**, entender **sentimento do time** durante a entrega.
  - Necessita visibilidade **agregada** e também **por pessoa** (com cuidados).

### Usuários secundários
- **Gestão (EM/PM)**
  - Vê todas as seções do relatório/dashboard, **exceto** qualquer visão por pessoa.

### Administrador
- **Admin**
  - Configura integração com Jira e permissões/roles.
  - Pode mapear papéis por **grupos/roles do Jira** e também fazer **override manual**.

---

## 4. Escopo Principal do MVP

### 4.1 Integração
- **Apenas Jira**, com design de produto pensado para futura extensão a outras ferramentas (ex.: GitHub, Slack), mas **fora do MVP**.

### 4.2 Funcionalidades centrais
1. **Análise das interações em tickets**
   - Mudanças de escopo (inclui detecção de “ajustes inconsistentes”)
   - Inconsistências em ajustes (ex.: quando deveria ser nova tarefa)
   - Inferência de sentimento (agregado por sprint/período) baseada em textos

2. **Geração de relatórios completos**
   - Dashboard web (múltiplas páginas)
   - Exportação em PDF (**formato TBD**, definido depois)

---

## 5. Unidades de Análise e Filtros

### Unidade principal (MVP)
- **Sprint**
- **Período personalizável** (intervalo de datas)

### Tipos de ticket
- **Todos os issue types do Jira**.

### Recorte organizacional (TBD)
- Projeto / Board / JQL salvo: **definir depois**.

---

## 6. Fontes de Dados (ticket)

O MVP usa apenas:

- **Histórico de mudanças (changelog)**: status, description, assignee, labels, story points etc.
- **Descrição do ticket**
- **Comentários**

> Campos customizados, links externos, anexos e outras ferramentas ficam fora do MVP (podem entrar depois).

---

## 7. Fluxo do Usuário no MVP

### 7.1 Primeiro acesso (obrigatório)
1. **Conectar Jira** (token + URL)
2. **Mapear status**
   - Definir quais status representam:
     - **Início do trabalho**
     - **Finalizado**

Após concluir (1) e (2):
- O sistema **sincroniza automaticamente** e gera o **primeiro relatório do sprint atual (em andamento)**.

### 7.2 Relatório do sprint atual
- Modelo: **snapshot atualizado** (sem versionamento no MVP).
- Frequência de atualização: **TBD**.

### 7.3 Pós-encerramento do sprint
- Mesmo após o sprint encerrar, o usuário pode **reprocessar** o relatório (caso tickets mudem depois).

---

## 8. Estrutura do Dashboard (MVP)

O dashboard terá **múltiplas páginas**:

1. **Resumo Executivo** (landing)
2. **Saúde do Escopo**
3. **Retrabalho & Instabilidade**
4. **Qualidade de Contexto/Documentação**
5. **Sentimento do Time**
6. **Pessoas** (apenas Tech Lead)

> O MVP **não** terá alertas/flags visuais (semáforos) — apenas dados, listas e o resumo executivo.

---

## 9. Relatórios (conteúdo do MVP)

### 9.1 Resumo Executivo (landing)
- Formato: **3–7 bullets**
- Conteúdo: foco em **diagnóstico** (o que aconteceu e por quê)
- Sem recomendações automáticas no MVP (apenas diagnóstico)

### 9.2 Saúde do Escopo
Métricas principais do MVP:
- **% de tickets com mudança grande de descrição após início**
- **% de tickets com novos requisitos surgindo em comentários**
- **% de tickets com variação de Story Points**
- **Top tickets com maior instabilidade de escopo** (lista)

> Limiar para “mudança grande” e sensibilidade: **TBD**.

### 9.3 Retrabalho & Instabilidade
Métricas principais do MVP:
- **Tickets com ping-pong** (muitas idas e voltas)
- **Tempo total em “In Progress”** (sinal de travamento)
- **Top tickets com maior retrabalho/instabilidade**
- **Principais motivos detectados** (baseado em texto), por exemplo:
  - falta de clareza
  - dependência/bloqueio
  - bug recorrente
  - mudança de prioridade

> Comparação com sprint/período anterior: fora do MVP (evolução futura).

### 9.4 Qualidade de Contexto/Documentação
Critérios do MVP (com regras adaptativas por tipo de ticket):
- **Descrição mínima** (estrutura/tamanho)
- **Critérios de aceite**
- **Passos para reproduzir** (especialmente para bugs)
- **Impacto/objetivo do pedido** (“por que isso importa?”)

Saída do MVP:
- **Nota 0–100**
- **Categoria: Baixa / Média / Alta**

### 9.5 Sentimento do Time (agregado)
Escopo do sentimento no MVP:
- **Agregado por sprint/período** (panorama do time)

Formato do MVP:
- **Score geral 1–5**
- Dimensões (todas no MVP):
  - Frustração
  - Confiança
  - Pressão/Urgência
  - Clareza de requisitos
  - Colaboração
  - Risco/Alerta

Evidências no MVP:
- Sempre incluir evidências (trechos) para justificar os scores
- **2 trechos por dimensão** (12 evidências no total por sprint/período)
- **Anonimizado por padrão** (não mostrar autor)

---

## 10. Top Tickets para Ação (MVP)

### 10.1 Priorização
- **Score composto** (mistura ponderada) com base em:
  - risco de escopo (mudanças de descrição, requisitos novos, variação de story points)
  - retrabalho/instabilidade (ping-pong, travamentos)
  - qualidade de contexto/documentação
  - contribuição para sentimento/dimensões

> Pesos do score composto: **TBD**.

### 10.2 Quantidade
- **Top 5 tickets** por padrão.

### 10.3 O que exibir por ticket (MVP)
Para cada ticket no Top 5:
- **Key + título**
- **Linha do tempo resumida** (mudanças-chave)
- **Link para o Jira**

#### Linha do tempo resumida (eventos do MVP)
- **Alterações grandes de descrição**
- **Mudança de Story Points**
- **Momento de “novo requisito” detectado** (com comentário-chave)

#### Classificação de “novo requisito” (MVP)
Quando detectar requisito novo em comentário, classificar em:
- Escopo novo / feature adicional
- Bug descoberto durante execução
- Dependência externa / bloqueio
- Mudança de prioridade / urgência
- Ajuste de regra de negócio / requisito
- Correção de entendimento (mal refinado)

---

## 11. Visão por Pessoa (apenas Tech Lead)

### 11.1 Acesso
- Somente **Tech Lead** vê a página **Pessoas** e qualquer visão individual.

### 11.2 Como acessar (MVP)
- Lista de pessoas (ordem **alfabética**, sem ranking)
- Dropdown/busca para selecionar pessoa
- Ambos disponíveis

### 11.3 Insights por pessoa (MVP)
- Participação em tickets com **retrabalho/instabilidade** (reaberturas/ping-pong)
- Contribuição para sentimento (ex.: dimensão “frustração” aparece mais em tickets com interação da pessoa)
- Padrões de colaboração, usando sinais:
  - Frequência de participação (comentários)
  - Tempo médio até primeira resposta (quando aplicável)
  - Quantidade de mensagens “destravadoras”
  - Quantidade de perguntas de clarificação
  - Participação em tickets com ping-pong

> Importante: no MVP, não haverá recomendações automáticas, apenas diagnóstico e contexto.

---

## 12. Permissões e Controle de Acesso (MVP)

Papéis existentes no MVP:
- **Admin**
- **Tech Lead**
- **Gestão (EM/PM)**

Regras:
- Tech Lead: acesso total (inclui visão por pessoa)
- Gestão: acesso a todas as seções, **exceto** visão por pessoa
- Admin: configura integração e permissões

Definição de papéis:
- **Mapeamento por grupos/roles do Jira** + **override manual**.

---

## 13. Requisitos Funcionais (MVP)

### Must-have
- Conectar ao Jira e sincronizar dados necessários
- Configuração de “início do trabalho” e “finalizado”
- Gerar automaticamente relatório do sprint atual após configuração
- Dashboard multi-páginas com as 6 seções definidas
- Sentimento agregado 1–5 + dimensões (com evidências)
- Top 5 tickets por score composto (com timeline e link Jira)
- Visão por pessoa restrita a Tech Lead
- Exportação para PDF (**formato TBD**)

### Nice-to-have (pós-MVP)
- Comparação com sprint/período anterior
- Alertas/flags visuais
- Chat de perguntas e respostas
- Integração com outras ferramentas além do Jira
- Envio automático por e-mail

---

## 14. Fora do Escopo (MVP)

- Chat para consultar tickets/relatórios
- Alertas/semáforos automáticos no dashboard
- Recomendações automáticas (ex.: “crie novo ticket”, “divida tarefa”)
- Comparação com período anterior
- Integrações além do Jira
- Especificações técnicas de implementação (ficam para outra fase)
- Definição do recorte Jira (Projeto/Board/JQL) — **TBD**
- Formato detalhado do PDF — **TBD**
- Thresholds/sensibilidade de detecção — **TBD**
- Frequência de atualização do snapshot — **TBD**

---

## 15. Métricas de Sucesso (MVP)

Indicadores sugeridos:
- Adoção: relatórios gerados por sprint/período
- Uso: visitas por seção do dashboard
- Ação: cliques em tickets do Top 5 (indo para o Jira)
- Qualidade: redução de tickets “Baixa” ao longo das semanas (observacional; comparação formal pode vir depois)
- Feedback qualitativo do Tech Lead: “me ajudou a enxergar X e agir em Y”

---

## 16. Riscos e Considerações

- Mudanças de processo variam por time (por isso a configuração de status é obrigatória)
- Linguagem e cultura influenciam sentimento (MVP é multilíngue; evidências ajudam a validar)
- Possibilidade de uso indevido da visão por pessoa (mitigação inicial: controle de acesso; demais guardrails podem ser adicionados depois)

---

## 17. Decisões pendentes (TBD)

- Recorte organizacional no Jira (Projeto/Board/JQL)
- Formato final do PDF (1–2 páginas vs completo)
- Limiar/sensibilidade de “mudança grande” na descrição
- Pesos do score composto do Top 5
- Frequência de atualização do snapshot

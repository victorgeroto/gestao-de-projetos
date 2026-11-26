# Gerenciamento dos Riscos — LabControl 4.0

- **Projeto:** LabControl 4.0 — Plataforma de Monitoramento Industrial Inteligente (IoT)
- **Disciplina:** Gestão de Projetos — Projeto Integrador IV (Avaliação 2)
- **Curso / Turma:** Tecnologia em Análise e Desenvolvimento de Sistemas — TADS4
- **Autor:** Victor Hugo Geroto Toledo (Gerente do Projeto)
- **Equipe:** Victor Hugo Geroto Toledo, Giovani Miamoto, Luciano Junior, José Eduardo, Tobias Perasi
- **Orientador:** Prof. Me. Deivison Takatu

---

## 1. Metodologia

Os riscos foram identificados por brainstorming da equipe, pela retrospectiva da Sprint 1 do PI-III (integração tardia entre frentes) e pela modelagem de ameaças STRIDE. Cada risco é descrito no formato **causa → evento → efeito**, avaliado por probabilidade (P) e impacto (I) e priorizado pela exposição **E = P × I**.

### 1.1 Escala de probabilidade

| Nível | Descrição | Referência |
|---|---|---|
| 1 | Muito baixa | < 10% de chance no semestre |
| 2 | Baixa | 10% a 30% |
| 3 | Média | 30% a 50% |
| 4 | Alta | 50% a 70% |
| 5 | Muito alta | > 70% |

### 1.2 Escala de impacto

| Nível | Prazo | Custo | Escopo / qualidade |
|---|---|---|---|
| 1 | Muito baixo | < 2 dias | < 1% da BAC | Imperceptível |
| 2 | Baixo | até 1 semana | 1% a 3% | Ajuste em item P2 |
| 3 | Médio | 1 a 2 semanas | 3% a 5% | Entrega secundária afetada |
| 4 | Alto | 2 a 3 semanas | 5% a 10% | Entrega principal comprometida |
| 5 | Muito alto | > 3 semanas ou perda da banca | > 10% | Reprovação ou produto inutilizável |

### 1.3 Classificação da exposição

| Faixa | Exposição (P × I) | Tratamento |
|---|---|---|
| Alto | ≥ 15 | Resposta imediata, revisão semanal, dono dedicado |
| Médio | 8 a 14 | Resposta planejada, revisão quinzenal |
| Baixo | ≤ 7 | Monitoramento na lista de observação |

## 2. Registro de riscos

| ID | Causa | Evento de risco | Impacto | P | I | E | Classe |
|---|---|---|---|---|---|---|---|
| R01 | Dependência entre as frentes API, Web e Mobile | Atraso na integração API↔Web↔Mobile | Marco M3 (02/10) adiado e cascata no caminho crítico | 4 | 4 | 16 | Alto |
| R02 | Autorização apenas por ID e ausência de rate limit | Vulnerabilidade crítica no pentest (BOLA/IDOR) | Reprovação em segurança e retrabalho | 3 | 5 | 15 | Alto |
| R03 | Rede instável do laboratório | Falha da demonstração ao vivo na banca | Perda de nota na banca (M7) | 3 | 5 | 15 | Alto |
| R04 | Trabalho/estágio dos integrantes | Indisponibilidade de integrante | Gargalo em pacote com responsável único | 4 | 3 | 12 | Médio |
| R05 | Arquivo `.env` versionado | Exposição de credenciais | Comprometimento do banco e de tokens | 3 | 4 | 12 | Médio |
| R06 | Ideias novas (realidade aumentada, chat com IA) | Aumento de escopo | Estouro de prazo e qualidade reduzida | 3 | 4 | 12 | Médio |
| R07 | Trabalho paralelo em branches longas | Conflitos de merge e quebra da `main` | Retrabalho e CI vermelho | 3 | 3 | 9 | Médio |
| R08 | Reenvio de lotes offline | Conflito na sincronização | Perda ou duplicação de apontamentos | 2 | 4 | 8 | Médio |
| R09 | Uso com luvas e sob luz intensa | Baixa usabilidade no chão de fábrica | Rejeição pelos operadores | 2 | 3 | 6 | Baixo |
| R10 | Mudança no calendário acadêmico | Alteração da data da banca | Compressão do cronograma | 2 | 3 | 6 | Baixo |
| R11 | Instância esquecida ligada | Custo de nuvem acima do previsto | Estouro do orçamento não-pessoal | 2 | 2 | 4 | Baixo |

## 3. Matriz probabilidade × impacto (5×5)

| P \ I | 1 Muito baixo | 2 Baixo | 3 Médio | 4 Alto | 5 Muito alto |
|---|---|---|---|---|---|
| **5 Muito alta** | | | | | |
| **4 Alta** | | | R04 (12) | **R01 (16)** | |
| **3 Média** | | | R07 (9) | R05 (12), R06 (12) | **R02 (15), R03 (15)** |
| **2 Baixa** | | R11 (4) | R09 (6), R10 (6) | R08 (8) | |
| **1 Muito baixa** | | | | | |

**Priorização:** 1º R01 (16) · 2º R02 e R03 (15) · 3º R04, R05 e R06 (12) · 4º R07 (9) · 5º R08 (8) · 6º R09 e R10 (6) · 7º R11 (4).

## 4. Plano de respostas

| ID | Estratégia | Ação preventiva | Gatilho | Ação contingencial | Dono |
|---|---|---|---|---|---|
| R01 | Mitigar | Contrato OpenAPI congelado na Sprint 2, mocks para web/mobile, checkpoint de integração no meio de cada sprint | Endpoint do contrato não entregue até a metade da sprint | Usar mocks na review e priorizar a integração como P0 na sprint seguinte | Luciano Junior |
| R02 | Mitigar | STRIDE antes de codar, autorização por recurso (setor nas claims JWT), rate limiting | Achado alto/crítico no DAST ou no pentest | Mudança emergencial (hotfix), reteste e relatório de antes e depois | Giovani Miamoto |
| R03 | Mitigar + contingência | Stack Docker local offline, dados sintéticos (`dump.sql`), ensaio geral na semana anterior | Falha de rede ou de serviço no ensaio ou na banca | Rodar a stack local sem internet ou exibir o vídeo gravado da demonstração | Luciano Junior |
| R04 | Mitigar | Pareamento por frente, documentação no README, WIP limit, redistribuição na Weekly | Card parado há mais de 3 dias ou ausência na Weekly | Redistribuir o card ao par de backup | Victor Hugo Geroto Toledo |
| R05 | Evitar | Secret scanning no CI, `.env.example`, segredos no GitHub Actions | Alerta do scanner ou segredo encontrado em commit | Rotacionar chaves e senhas imediatamente e limpar o histórico | Giovani Miamoto |
| R06 | Evitar | Controle de mudanças; itens novos entram no backlog como P2 | Pedido de funcionalidade fora da EAP | Avaliar o impacto no Nível 3 (equipe + orientador) | Victor Hugo Geroto Toledo |
| R07 | Mitigar | Branch protection, CI obrigatório, PRs pequenos, revisão ≤ 24 h | CI vermelho na `main` | Reverter o merge e corrigir em branch | Giovani Miamoto |
| R08 | Mitigar | `X-Idempotency-Key` (UUID gerado no SQLite) e testes em modo avião | Registro duplicado na homologação | Script de deduplicação e reprocessamento da fila | José Eduardo |
| R09 | Mitigar | Teste com operadores, toque ≥ 48 dp, alto contraste | Taxa de tarefas sem erro < 90% | Ajuste de UI priorizado antes da release | Tobias Perasi |
| R10 | Aceitar (ativa) | Folga de 1 semana antes da banca | Comunicado oficial de mudança de data | Replanejar a fase F5 usando a folga | Victor Hugo Geroto Toledo |
| R11 | Mitigar | Alerta de orçamento AWS e desligamento fora do horário | Gasto mensal > R$ 250,00 | Desligar recursos e usar a reserva de contingência | Luciano Junior |

## 5. Situação dos riscos (posição em 20/11/2026)

| ID | Situação | Observação |
|---|---|---|
| R01 | Encerrado | Contrato OpenAPI e checkpoints evitaram o atraso; M3 cumprido em 02/10/2026. |
| **R02** | **Ocorreu — tratado** | O pentest encontrou **BOLA/IDOR** na consulta de máquinas e **falta de rate limit** na telemetria. As correções (autorização por setor e limite de 60 requisições por minuto) foram retestadas: HTTP 403 e HTTP 429. Também foram tratados a exposição de stack trace e o replay na sincronização. Resultado: 0 vulnerabilidade alta aberta (M4 em 06/11/2026). |
| R03 | Ativo | Ensaio geral previsto para 01/12/2026; vídeo de backup em produção. |
| R04 | Ativo | Sem ocorrência grave; uma redistribuição de card em outubro. |
| **R05** | **Ocorreu — tratado** | Arquivo `.env` encontrado versionado no repositório da API. Ações: rotação das credenciais, criação de `.env.example` e secret scanning no CI. |
| R06 | Controlado | Realidade aumentada e chat com IA avançado mantidos como P2 (fora do escopo). |
| R07 | Controlado | Branch protection ativa e CI 100% verde na `main`. |
| R08 | Encerrado | Idempotência validada em modo avião. |
| R09 | Controlado | Validação com usuários: 96% de tarefas sem erro. Ajustes de contraste em DEBT-04. |
| R10 | Ativo | Banca mantida para 08/12/2026. |
| R11 | Controlado | Gasto dentro do previsto; contingência não acionada (R$ 0,00). |

## 6. Monitoramento e controle dos riscos

- **Checkpoint de riscos quinzenal**, realizado na Weekly Sync, para revisar P, I, gatilhos e situação de cada risco.
- **Riscos altos (E ≥ 15)** são revisados toda semana pelo dono e aparecem no relatório de status ao orientador.
- **Novos riscos** podem ser abertos por qualquer integrante como issue `tipo: risco`. O Gerente do Projeto os avalia em até 2 dias.
- **Indicadores:** número de riscos abertos por classe, riscos ocorridos, reserva de contingência consumida (R$ 0,00 até 20/11) e tempo de resposta aos gatilhos.
- **Encerramento:** ao final do projeto, os riscos remanescentes viram débitos técnicos ou recomendações para o 5º semestre.

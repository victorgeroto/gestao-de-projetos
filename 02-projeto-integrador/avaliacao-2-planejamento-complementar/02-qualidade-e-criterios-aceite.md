# Gerenciamento da Qualidade e Critérios de Aceitação — LabControl 4.0

- **Projeto:** LabControl 4.0 — Plataforma de Monitoramento Industrial Inteligente (IoT)
- **Disciplina:** Gestão de Projetos — Projeto Integrador IV (Avaliação 2)
- **Curso / Turma:** Tecnologia em Análise e Desenvolvimento de Sistemas — TADS4
- **Autor:** Victor Hugo Geroto Toledo (Gerente do Projeto)
- **Equipe:** Victor Hugo Geroto Toledo, Giovani Miamoto, Luciano Junior, José Eduardo, Tobias Perasi
- **Orientador:** Prof. Me. Deivison Takatu

---

## 1. Padrões e requisitos de qualidade adotados

| Referência | Aplicação no LabControl 4.0 |
|---|---|
| **PMBOK** (gerenciamento da qualidade) | Planejar, gerenciar e controlar a qualidade com critérios definidos antes da execução. |
| **ISO/IEC 25010** | Características avaliadas: adequação funcional, usabilidade, confiabilidade, segurança e eficiência de desempenho. |
| **OWASP Top 10 / ASVS** | Base para a modelagem STRIDE, a varredura DAST (OWASP ZAP) e o pentest. |
| **LGPD** (Lei 13.709/2018) | Minimização de dados pessoais; validação com usuários anonimizados (OPERADOR-01, OPERADOR-02, SUPERVISOR-01). |
| **Definition of Ready (DoR)** | Card só entra em execução com responsável, critérios de aceite em checklist, dependências resolvidas ou mockadas e artefato final definido. |
| **Definition of Done (DoD)** | Build limpo, testes executados, PR aprovado por pelo menos 1 revisor, documentação atualizada e evidência registrada na issue. |
| **Conventional Commits** e branch protection | Rastreabilidade das mudanças; proibição de push direto na `main`. |

## 2. Indicadores de qualidade, metas e resultados

| Indicador | Meta | Resultado | Situação |
|---|---|---|---|
| Tempo médio de reconhecimento de falha (MTTA) | < 2 min | 1 min 12 s | Atingida |
| Tempo de localização do ativo na planta | < 1 min | 38 s | Atingida |
| Esforço administrativo por operador | < 10 min/dia | 5 min/dia | Atingida |
| Taxa de tarefas concluídas sem erro | > 90% | 96% | Atingida |
| Vulnerabilidades altas/críticas abertas | 0 | 0 | Atingida |
| Latência do alerta (sensor → tela) | ≤ 5 s | Verificada na homologação | Atingida |
| Pipelines de CI verdes na `main` | 100% | 100% | Atingida |
| Tempo de revisão de PR | ≤ 24 h | Dentro do SLA | Atingida |
| Cobertura de testes nos serviços críticos | ≥ 60% | Em acompanhamento (débito DEBT-03 para E2E) | Parcial |

## 3. Critérios de aceitação das entregas principais

| Entrega (EAP) | Critérios de aceitação | Responsável | Aprovador |
|---|---|---|---|
| **1.4 API .NET 9** (BE) | Autenticação JWT com perfis; CRUD de plantas, setores e máquinas; ingestão de métricas IoT; Swagger publicado; erros sem stack trace; autorização por recurso (retorna 403 a usuário de outro setor). | Luciano Junior | Victor Hugo Geroto Toledo |
| **1.5 Web** (WEB) | Dashboard e planta baixa atualizam em até 5 s após o evento; alerta muda a cor do ativo; layout responsivo; testes Playwright do fluxo de login e de alerta passando. | Tobias Perasi | Victor Hugo Geroto Toledo |
| **1.6 Mobile** (MOB) | Login com token em SecureStore; apontamento salvo offline em SQLite; sincronização sem duplicidade (X-Idempotency-Key); botões ≥ 48 dp. | José Eduardo | Victor Hugo Geroto Toledo |
| **1.7 IoT** (IOT) | `docker compose up` sobe Mosquitto, Node-RED e publicador; tópico `labcontrol/machines/metrics` padronizado; simulador reproduz falha térmica. | Luciano Junior | Giovani Miamoto |
| **1.2 Governança** (GOV) | RACI, política de mudanças, CI, runbooks de incidentes e matriz controle-evidência publicados no `labcontrol-docs`. | Giovani Miamoto | Victor Hugo Geroto Toledo |
| **1.3 Segurança** (SEC) | STRIDE documentado; DAST autenticado executado; achados corrigidos e retestados; relatório de pentest em PDF; 0 vulnerabilidade alta aberta. | Giovani Miamoto | Docente de Segurança |
| **1.8 Validação e release** (NEG/REL) | Sessão com usuários realizada com os indicadores da seção 2 medidos; release v4.0.0 reproduzível em clone limpo; relatório final entregue. | Victor Hugo Geroto Toledo | Banca docente do PI-IV |

## 4. Atividades de verificação e validação

| Atividade | Tipo | Quando | Responsável | Evidência |
|---|---|---|---|---|
| Revisão de PR por par (checklist padrão) | Verificação | Todo PR (SLA 24 h) | Revisor designado | Aprovação no GitHub |
| Pipeline de CI (build, lint, testes, checagem de links e de segredos) | Verificação | Todo push/PR | Giovani Miamoto | GitHub Actions |
| Testes unitários e de integração da API | Verificação | Por sprint | Luciano Junior | Relatório de testes |
| Testes E2E Playwright (web) | Verificação | Por sprint | Tobias Perasi | Relatório Playwright |
| Teste em modo avião (mobile offline) | Verificação | Sprints 5 e 6 | José Eduardo | Vídeo e registro na issue |
| Modelagem STRIDE, DAST (OWASP ZAP) e pentest | Verificação | 05/10 a 06/11/2026 | Giovani Miamoto | Relatório de pentest (PDF) |
| Homologação integrada ponta a ponta | Validação | 02/11 a 20/11/2026 | Victor Hugo Geroto Toledo | Checklist de homologação |
| Sessão de validação com usuários | Validação | 13/11/2026 | Victor Hugo Geroto Toledo | `docs/negocio/validacao.md` |
| Sprint Review com o orientador | Validação | Quinzenal | Equipe | Ata da review |

### 4.1 Resultado da validação com usuários (13/11/2026)

Foram avaliados três cenários: alerta térmico na máquina CNC-02 (82 °C), localização do ativo na planta baixa e apontamento de manutenção offline no subsolo.

| Indicador | Processo anterior | Resultado | Ganho |
|---|---|---|---|
| MTTA | 18 a 25 min | 1 min 12 s | −94% |
| Localização do ativo | 6 a 10 min | 38 s | Despacho imediato |
| Esforço administrativo | 40 min/dia | 5 min/dia | −35 min/dia por operador |
| Tarefas sem erro | 72% | 96% | +24 p.p. |

Limitações encontradas: baixo contraste da planta baixa sob luz intensa (tratado em WEB-06 e no débito DEBT-04) e imprecisão do toque com luvas (botões ampliados para ≥ 48 dp).

## 5. Responsáveis pela qualidade

| Papel | Integrante | Responsabilidade |
|---|---|---|
| Gerente do Projeto | Victor Hugo Geroto Toledo | Aprovar entregas, conduzir a homologação e a validação com usuários, consolidar indicadores. |
| Garantia da qualidade e segurança | Giovani Miamoto | Manter o CI, os checklists de PR, o STRIDE, o DAST e o pentest; auditar a DoD. |
| Qualidade do backend e IoT | Luciano Junior | Testes da API, contratos OpenAPI e reprodutibilidade do Docker Compose. |
| Qualidade mobile | José Eduardo | Testes offline/sincronização e ergonomia do app. |
| Qualidade web e UX | Tobias Perasi | Testes Playwright, acessibilidade e usabilidade da planta baixa. |
| Aceite final | Banca docente do PI-IV | Aceite das entregas na banca de 08/12/2026. |

## 6. Tratamento de problemas e não conformidades

1. **Registro:** toda não conformidade vira issue com rótulo `tipo: bug` ou `tipo: segurança`, prioridade (P0 crítico, P1 alto valor, P2 desejável), passos para reproduzir e evidência.
2. **Análise:** o responsável pelo pacote identifica a causa raiz (5 porquês ou Ishikawa quando recorrente) em até 2 dias úteis para P0.
3. **Correção:** correção em branch `fix/<ID>`; P0 de segurança segue o fluxo de mudança emergencial (hotfix com revisão imediata).
4. **Reteste:** a correção só é encerrada após reteste com evidência de antes e depois. Exemplo: o achado BOLA/IDOR passou a retornar HTTP 403, e a falta de rate limit passou a retornar HTTP 429 após 60 requisições por minuto.
5. **Prevenção:** a lição é registrada na retrospectiva e, quando aplicável, transformada em regra do CI ou em item da DoD.
6. **Risco residual:** limitações não corrigíveis no semestre são aceitas formalmente e viram débitos técnicos (ex.: mTLS no MQTT, DEBT-02).

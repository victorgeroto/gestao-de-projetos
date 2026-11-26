# Apresentação Final — LabControl 4.0

- **Projeto:** LabControl 4.0 — Plataforma de Monitoramento Industrial Inteligente (IoT)
- **Disciplina:** Gestão de Projetos — Projeto Integrador IV (Avaliação 2)
- **Curso / Turma:** Tecnologia em Análise e Desenvolvimento de Sistemas — TADS4
- **Autor / Apresentador principal:** Victor Hugo Geroto Toledo (Gerente do Projeto)
- **Equipe:** Victor Hugo Geroto Toledo, Giovani Miamoto, Luciano Junior, José Eduardo, Tobias Perasi
- **Orientador:** Prof. Me. Deivison Takatu
- **Data da banca:** 08/12/2026 — duração prevista: 15 minutos + perguntas

---

## 1. Divisão das falas

| Bloco | Slides | Tempo | Quem apresenta |
|---|---|---|---|
| Abertura, problema e objetivos | 1–2 | 2 min | Victor Hugo Geroto Toledo |
| Escopo, EAP e cronograma | 3–4 | 3 min | Victor Hugo Geroto Toledo |
| Solução técnica e demonstração | 5 | 4 min | Luciano Junior, Tobias Perasi, José Eduardo |
| Custos e qualidade | 6–7 | 2 min | Victor Hugo Geroto Toledo |
| Riscos e segurança | 8 | 2 min | Giovani Miamoto |
| Resultados, lições e encerramento | 9–10 | 2 min | Victor Hugo Geroto Toledo |

## 2. Roteiro dos slides

| # | Título | Conteúdo |
|---|---|---|
| 1 | LabControl 4.0 | Nome do projeto, PI-IV, Turma TADS4, equipe de 5 integrantes, orientador. |
| 2 | Problema e objetivos | MTTA de 18 a 25 min, procura física do ativo, fichas de papel. Objetivo geral e OE1 a OE5 (SMART). |
| 3 | Escopo e EAP | 8 pacotes: GP, GOV, SEC, BE, WEB, MOB, IOT, NEG/REL; principais exclusões (hardware em produção, lojas de apps, corte para Spring Boot). |
| 4 | Cronograma | 5 fases (03/08 a 11/12/2026), marcos M1 a M8, caminho crítico até a banca. |
| 5 | Arquitetura e demonstração | Sensores simulados → Mosquitto/Node-RED → API .NET 9 + PostgreSQL → Web (planta baixa) e Mobile (offline). Demonstração: alerta térmico na CNC-02 e apontamento em modo avião. |
| 6 | Custos | BAC R$ 47.850,00; contingência de 10% (R$ 4.785,00); total R$ 52.635,00; EVM em 20/11: CPI 1,01, SPI 0,98. |
| 7 | Qualidade | ISO/IEC 25010, OWASP, LGPD, DoR/DoD; CI 100% verde; resultados da validação com usuários. |
| 8 | Riscos e segurança | Matriz 5×5; R01–R03 como altos; R02 e R05 ocorreram e foram tratados (BOLA/IDOR → 403; rate limit → 429; `.env` → rotação). |
| 9 | Resultados | MTTA 1 min 12 s (−94%), localização em 38 s, 5 min/dia de esforço, 96% de acerto, 0 vulnerabilidade alta. |
| 10 | Lições e próximos passos | 5 lições aprendidas; débitos DEBT-01 a DEBT-04; agradecimentos e perguntas. |

## 3. Roteiro de fala

**Slide 1–2 — Victor:** "Boa noite, professor Deivison e membros da banca. Somos a equipe do LabControl 4.0, da turma TADS4. Na indústria e nos laboratórios, uma falha de máquina leva de 18 a 25 minutos para ser percebida, porque depende de inspeção visual. Nosso objetivo no PI-IV foi consolidar uma plataforma integrada, do sensor até o celular do operador, para reduzir esse tempo para menos de 2 minutos, com segurança validada e teste com usuários."

**Slide 3–4 — Victor:** "Organizamos o trabalho em uma EAP com 8 pacotes, que vão da gestão à entrega integrada. Deixamos explícito o que não faríamos neste semestre, como hardware em produção e publicação nas lojas, para proteger o prazo. O cronograma tem 5 fases e 8 marcos. O caminho crítico passa pelo contrato da API, pela autenticação e pela ingestão MQTT, por isso essas atividades começaram primeiro."

**Slide 5 — Luciano, Tobias e José:**
- Luciano: "A telemetria chega pelo broker Mosquitto e é processada pela API em .NET 9 com PostgreSQL. Vou simular a CNC-02 chegando a 82 °C."
- Tobias: "Na planta baixa web, a máquina fica vermelha em poucos segundos e o supervisor localiza o ativo sem sair da sala."
- José: "No celular, em modo avião, o técnico registra a manutenção. Quando a conexão volta, a fila sincroniza sem duplicar registros, graças à chave de idempotência."

**Slide 6–7 — Victor:** "Como é um projeto acadêmico, tratamos as horas da equipe como custo de oportunidade: 950 horas, numa linha de base de R$ 47.850,00, com 10% de contingência. Em 20 de novembro, o CPI estava em 1,01 e o SPI em 0,98, ou seja, dentro do custo e com um atraso pequeno, absorvido pela folga. A qualidade foi garantida por CI obrigatório, revisão de PR em até 24 horas e critérios de aceite definidos antes do desenvolvimento."

**Slide 8 — Giovani:** "Classificamos 11 riscos por probabilidade e impacto. Dois ocorreram. No pentest encontramos uma falha de BOLA/IDOR e a ausência de rate limit; corrigimos e retestamos, e hoje a API responde 403 e 429. Também encontramos um `.env` versionado, rotacionamos as credenciais e colocamos verificação de segredos no CI. Fechamos com zero vulnerabilidade alta aberta."

**Slide 9–10 — Victor:** "Na validação com operadores, o tempo de reconhecimento de falhas caiu de até 25 minutos para 1 minuto e 12 segundos, e a taxa de acerto subiu de 72% para 96%. As principais lições: automatizar a governança, modelar ameaças antes de codar e tratar o offline como requisito. Deixamos quatro débitos técnicos documentados para o próximo semestre. Obrigado; estamos à disposição para perguntas."

## 4. Justificativa das principais decisões (para perguntas da banca)

| Decisão | Justificativa |
|---|---|
| Telemetria simulada em vez de hardware em produção | Elimina dependência de compras e de acesso à fábrica; o kit ESP32 serve apenas para a bancada. |
| Manter a API em .NET 9 e adiar o corte para Spring Boot | Reduz o risco no caminho crítico; a migração foi mapeada (BE-01) e virou DEBT-01. |
| Reserva de contingência de 10% | Compatível com riscos médios e altos sem impacto financeiro grande. |
| Validação anônima com usuários | Cumpre a LGPD e mede valor de negócio, não apenas métricas de software. |
| Demonstração em Docker local, com vídeo de backup | Resposta ao risco R03 (rede do laboratório). |

## 5. Plano de contingência da apresentação

1. Stack completa rodando localmente via `docker compose up`, sem dependência de internet.
2. Vídeo gravado da demonstração, pronto para ser exibido.
3. Slides exportados em PDF em dois dispositivos.
4. Ensaio geral em 01/12/2026 com cronometragem.

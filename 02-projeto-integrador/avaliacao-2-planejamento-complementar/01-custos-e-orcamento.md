# Gerenciamento de Custos e Orçamento — LabControl 4.0

- **Projeto:** LabControl 4.0 — Plataforma de Monitoramento Industrial Inteligente (IoT)
- **Disciplina:** Gestão de Projetos — Projeto Integrador IV (Avaliação 2)
- **Curso / Turma:** Tecnologia em Análise e Desenvolvimento de Sistemas — TADS4
- **Autor:** Victor Hugo Geroto Toledo (Gerente do Projeto)
- **Equipe:** Victor Hugo Geroto Toledo, Giovani Miamoto, Luciano Junior, José Eduardo, Tobias Perasi
- **Orientador:** Prof. Me. Deivison Takatu
- **Instituição:** UniSENAI-SP — Campus Sorocaba (Santa Rosália) — 2026

---

## 1. Objetivo

Identificar os principais itens de custo do LabControl 4.0 no Projeto Integrador IV (03/08/2026 a 11/12/2026), apresentar as estimativas e premissas adotadas, consolidar a linha de base de custos (BAC) e o orçamento total, e definir como os custos serão acompanhados e como desvios serão tratados.

## 2. Premissas e hipóteses de estimativa

Por se tratar de um projeto acadêmico, não há desembolso salarial real. Para fins de planejamento e controle, foram adotadas as hipóteses abaixo:

| # | Premissa / hipótese | Justificativa |
|---|---|---|
| H1 | O custo de pessoal é tratado como **custo de oportunidade** (horas dedicadas × valor/hora de mercado júnior). | Permite medir esforço e aplicar EVM mesmo sem folha de pagamento. |
| H2 | Dedicação de **10 h/semana por integrante durante 19 semanas = 190 h por pessoa (950 h no total)**. | Carga compatível com as demais disciplinas e com trabalho/estágio dos integrantes. |
| H3 | Valor/hora: **R$ 60,00** para o Gerente do Projeto e **R$ 45,00** para os demais papéis técnicos. | Referência de mercado para profissionais em início de carreira na região de Sorocaba. |
| H4 | Nuvem AWS (EC2 + RDS + S3) apenas para homologação, **R$ 250,00/mês por 5 meses**. | Ambiente de produção real está fora do escopo; demonstração roda em Docker local. |
| H5 | Ferramentas com licença educacional ou gratuita (GitHub Education, Figma Education, Expo, OWASP ZAP, Node-RED) têm custo **R$ 0,00**. | Licenças compatíveis com uso acadêmico. |
| H6 | Smartphones e notebooks de teste são equipamentos próprios dos integrantes (sem custo ao projeto). | Evita aquisição de hardware de uso geral. |
| H7 | Reserva de contingência de **10% sobre a BAC**, administrada pelo Gerente do Projeto. | Cobre riscos identificados (R01–R11) com impacto financeiro. |

## 3. Itens de custo e estimativas

| ID | Categoria | Item | Cálculo | Responsável | Valor (R$) |
|---|---|---|---|---|---:|
| C01 | Pessoal | Gerente do Projeto / Scrum Master (Victor Hugo Geroto Toledo) | 190 h × R$ 60 | Victor | 11.400,00 |
| C02 | Pessoal | Governança e Segurança (Giovani Miamoto) | 190 h × R$ 45 | Victor | 8.550,00 |
| C03 | Pessoal | Backend & IoT (Luciano Junior) | 190 h × R$ 45 | Victor | 8.550,00 |
| C04 | Pessoal | Mobile (José Eduardo) | 190 h × R$ 45 | Victor | 8.550,00 |
| C05 | Pessoal | Frontend Web / UX (Tobias Perasi) | 190 h × R$ 45 | Victor | 8.550,00 |
| | | **Subtotal pessoal** | 950 h | | **45.600,00** |
| C06 | Infraestrutura | Nuvem AWS (EC2 + RDS + S3, homologação) | 5 meses × R$ 250 | Luciano | 1.250,00 |
| C07 | Infraestrutura | Domínio + certificado | anual | Luciano | 80,00 |
| C08 | Hardware | Kit de prototipagem ESP32 + sensores (bancada da banca) | 1 kit | Luciano | 650,00 |
| C09 | Validação | Sessão de validação com usuários (deslocamento/lanche) | 1 sessão | Victor | 150,00 |
| C10 | Apresentação | Material da banca (impressão/banner) | 1 | Victor | 120,00 |
| C11 | Software | GitHub Education, Figma Education, Expo, OWASP ZAP, Node-RED | licenças gratuitas | Giovani | 0,00 |
| | | **Subtotal não-pessoal** | | | **2.250,00** |

## 4. Orçamento consolidado

| Componente | Valor (R$) | % da BAC |
|---|---:|---:|
| Pessoal (custo de oportunidade) | 45.600,00 | 95,3% |
| Não-pessoal (desembolso efetivo) | 2.250,00 | 4,7% |
| **Linha de base de custos (BAC)** | **47.850,00** | 100% |
| Reserva de contingência (10% da BAC) | 4.785,00 | — |
| **Orçamento total do projeto** | **52.635,00** | — |

O desembolso financeiro real do grupo limita-se ao subtotal não-pessoal (R$ 2.250,00), acrescido, se necessário, da reserva de contingência.

### 4.1 Distribuição por pacote da EAP (estimativa de esforço)

| Pacote EAP | Principal responsável | Horas | Custo (R$) |
|---|---|---:|---:|
| 1.1 Gestão de Projetos (GP) | Victor | 120 | 7.200,00 |
| 1.2 Governança de TI (GOV) | Giovani | 95 | 4.275,00 |
| 1.3 Cibersegurança e Pentest (SEC) | Giovani | 95 | 4.275,00 |
| 1.4 Backend & APIs (BE) | Luciano | 140 | 6.300,00 |
| 1.5 Frontend Web (WEB) | Tobias | 170 | 7.650,00 |
| 1.6 Mobile (MOB) | José | 170 | 7.650,00 |
| 1.7 IoT & MQTT (IOT) | Luciano | 50 | 2.250,00 |
| 1.8 Negócio, Validação e Entrega (NEG/REL) | Victor | 70 + 40 (apoio técnico) | 6.000,00 |
| **Total pessoal** | | **950** | **45.600,00** |

> Observação: no pacote 1.8, 70 h são do Gerente do Projeto (R$ 4.200,00) e 40 h de apoio técnico da equipe na homologação (R$ 1.800,00).

## 5. Curva S — valor planejado (PV) acumulado

| Mês | PV no mês (R$) | PV acumulado (R$) | % da BAC |
|---|---:|---:|---:|
| Agosto/2026 | 10.500,00 | 10.500,00 | 21,9% |
| Setembro/2026 | 10.500,00 | 21.000,00 | 43,9% |
| Outubro/2026 | 11.800,00 | 32.800,00 | 68,5% |
| Novembro/2026 | 11.100,00 | 43.900,00 | 91,7% |
| Dezembro/2026 (até 11/12) | 3.950,00 | 47.850,00 | 100,0% |

```mermaid
xychart-beta
    title "Curva S - PV acumulado (R$ mil) - LabControl 4.0"
    x-axis [Ago, Set, Out, Nov, Dez]
    y-axis "R$ mil" 0 --> 50
    line [10.5, 21.0, 32.8, 43.9, 47.85]
```

Outubro concentra o maior valor planejado por somar o pico de desenvolvimento (Sprints 5 e 6), a compra do kit ESP32 e o início da fase de Governança e Segurança.

## 6. Acompanhamento pelo Valor Agregado (EVM) — posição em 20/11/2026

Medição realizada na semana 16 de 19, com o percentual concluído de cada pacote obtido no quadro Kanban (GitHub Projects 3) e as horas registradas nos check-ins.

| Métrica | Fórmula | Valor |
|---|---|---:|
| Valor planejado (PV) | 84% × BAC | R$ 40.194,00 |
| Valor agregado (EV) | 82% × BAC | R$ 39.237,00 |
| Custo real (AC) | horas registradas × valor/hora + despesas | R$ 38.900,00 |
| Índice de desempenho de custo (CPI) | EV / AC | 1,01 |
| Índice de desempenho de prazo (SPI) | EV / PV | 0,98 |
| Estimativa no término (EAC) | BAC / CPI | R$ 47.376,00 |
| Variação no término (VAC) | BAC − EAC | ≈ +R$ 474,00 |
| Reserva de contingência utilizada | — | R$ 0,00 |

**Interpretação:** o projeto está levemente abaixo do custo previsto (CPI 1,01) e com atraso pequeno (SPI 0,98), causado principalmente pelo retrabalho de segurança após o pentest (R02). O atraso está dentro da tolerância e é absorvido pela folga de uma semana antes da banca.

## 7. Controle de custos e tratamento de desvios

| Faixa | Condição | Ação | Quem decide |
|---|---|---|---|
| Verde | CPI e SPI entre 0,95 e 1,10 | Manter o plano; registrar no relatório quinzenal | Gerente do Projeto |
| Amarela | CPI ou SPI entre 0,90 e 0,95 | Análise de causa na Weekly Sync, replanejamento de tarefas, redistribuição de horas ou redução de WIP | Equipe (Nível 2) |
| Vermelha | CPI ou SPI < 0,90, ou uso da reserva > 50% | Solicitação de mudança formal, revisão do escopo (itens P2 saem da sprint) e comunicação ao Prof. Deivison | Equipe + orientador (Nível 3) |

Regras complementares:
1. Toda despesa não-pessoal é registrada como issue `tipo: aquisição` com o comprovante anexado.
2. A AWS tem alerta de orçamento configurado em R$ 250,00/mês (resposta ao risco R11), e as instâncias são desligadas fora do horário de testes.
3. O uso da reserva de contingência exige registro do risco que a motivou e aprovação na Weekly Sync.
4. O EVM é recalculado quinzenalmente, no checkpoint de riscos e custos, e apresentado no relatório de status ao orientador.

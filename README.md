# ISO/IEC 27001:2022 GRC Compliance AI Skill

[![ISO 27001:2022](https://img.shields.io/badge/ISO%2FIEC-27001%3A2022-0052cc.svg)](https://www.iso.org/standard/27001)
[![ISO 27005:2022](https://img.shields.io/badge/ISO%2FIEC-27005%3A2022-0052cc.svg)](https://www.iso.org/standard/75281.html)
[![Frameworks](https://img.shields.io/badge/Frameworks-LGPD%20%7C%20NIST%20CSF%202.0%20%7C%20SOC%202-006644.svg)](#crosswalk-regulatorio-e-frameworks)
[![License: MIT](https://img.shields.io/badge/License-MIT-333333.svg)](LICENSE)

Skill estruturada para agentes de Inteligência Artificial com foco na governança, implementação, avaliação de maturidade e auditoria de Sistemas de Gestão de Segurança da Informação (SGSI / ISMS) em conformidade com as normas ISO/IEC 27001:2022, ISO/IEC 27002:2022, ISO/IEC 27005 e legislações aplicáveis (LGPD/GDPR).

---

## Escopo e Objetivos

O propósito desta skill é direcionar modelos de linguagem e agentes autônomos para tarefas práticas de GRC (Governança, Riscos e Compliance), priorizando a geração de evidências auditáveis e artefatos técnicos em vez de respostas meramente conceituais.

### Principais Pilares

```
+-------------------------------------------------------------------------+
|                    ARQUITETURA DE GOVERNANCA E GRC                      |
+--------------------------+--------------------------+-------------------+
| 1. Governanca e Criterios| 2. Contexto e Ativos     | 3. Controles      |
|  * Matriz 5x5 ISO 27005  |  * Inventario CIA (A.5.9)|  * Baselines CIS  |
|  * Politica de Apetite   |  * ROPA / DPIA (LGPD)    |  * IRP (P1-P4)    |
|  * Classificacao Dados   |  * Gestao de Fornecedores|  * Secure SDLC    |
+--------------------------+--------------------------+-------------------+
```

- **Governança do SGSI (Cláusulas 4 a 10):** Estruturação do contexto da organização, escopo, liderança, objetivos de segurança da informação e comitês.
- **Gestão de Riscos (ISO 27005):** Metodologia de cálculo quantitativo e qualitativo ($Impacto \times Probabilidade$) com matriz 5x5 e definição de apetite a risco executivo.
- **Declaração de Aplicabilidade (SoA):** Avaliação pragmática dos 93 controles do Anexo A da ISO 27001:2022 distribuídos nos 4 novos domínios (Organizacional, Pessoas, Físico e Tecnológico).
- **Auditoria Interna e Não Conformidades (ISO 19011):** Roteiros de auditoria, critérios de amostragem e planos de ação corretiva (CAPA) com análise de causa raiz (5 Porquês / Diagrama de Ishikawa).
- **Adequação Regulatória Integrada:** Mapeamento de controles técnicos para exigências da LGPD (Artigos 16, 37, 38 e 46), NIST CSF 2.0 e SOC 2 Type II.

---

## Controles Recentes (Revisão ISO 27001:2022)

A skill incorpora os 11 novos controles introduzidos na revisão 2022:

| Controle | Descrição | Foco de Auditoria e Evidência |
|---|---|---|
| **A.5.7** | Threat Intelligence | Ingestão e análise de feeds de ameaças, IoCs e perfil de risco |
| **A.5.23** | Segurança de Serviços em Nuvem | Matriz de responsabilidade compartilhada e baselines cloud |
| **A.5.30** | Prontidão de TIC para Continuidade de Negócios | Validação de RTO, RPO e testes de contingência/failover |
| **A.7.4** | Monitoramento de Segurança Física | Sistemas de detecção de intrusão e vigilância patrimonial |
| **A.8.9** | Gestão de Configuração | Baselines de hardening (CIS Benchmarks) e prevenção de drift |
| **A.8.10** | Exclusão de Informações | Procedimentos de expurgo seguro e atendimento ao Art. 16 da LGPD |
| **A.8.11** | Mascaramento de Dados | Anonimização, pseudonimização e tokenização em ambientes |
| **A.8.12** | Prevenção contra Vazamento de Dados (DLP) | Regras de bloqueio de exfiltração em endpoints e redes |
| **A.8.16** | Monitoramento de Atividades | Coleta centralizada de logs, telemetria SIEM e detecção de anomalias |
| **A.8.23** | Filtragem Web | Políticas de bloqueio por categoria e DNS recursivo seguro |
| **A.8.28** | Codificação Segura | Gates de segurança no CI/CD (SAST, DAST, SCA) e code review |

---

## Como Utilizar

### Em Assistentes de Código (Antigravity, Cursor, Windsurf, Claude Code)
Adicione o arquivo `SKILL.md` ao diretório de contexto ou regras do seu workspace:
```bash
.agents/skills/iso27001-grc-compliance/SKILL.md
```

### Em Modelos de Linguagem e Custom GPTs
Copie o conteúdo de `SKILL.md` para o campo de instruções do seu agente ou projeto (Claude Projects, OpenAI Custom GPTs, etc.).

### Exemplos de Requisições Práticas
- *"Elabore uma Declaração de Aplicabilidade (SoA) considerando um ambiente corporativo baseado em SaaS e AWS."*
- *"Conduza uma análise de gap para o controle A.8.28 (Codificação Segura) em uma esteira GitHub Actions."*
- *"Estruture um formulário de solicitação de exceção de segurança com prazo de expiração e controles compensatórios."*
- *"Gere um relatório de Não Conformidade Maior para ausência de revisão periódica de acessos privilegiados (A.5.18)."*

---

## Estrutura de Arquivos

```text
├── SKILL.md          # Instruções técnicas e operacionais da skill
├── README.md         # Documentação e guia de integração
├── LICENSE           # Licença MIT
└── .gitignore        # Arquivos ignorados pelo controle de versão
```

---

## Autor

- **Uestcode** — [@Uestcode](https://github.com/Uestcode)

---

## Licença

Este projeto é disponibilizado sob a licença [MIT](LICENSE).

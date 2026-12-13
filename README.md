# GuardiAI — Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Repositório criado para o desafio prático da **DIO** (*GuardiAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades*), baseado no repositório de referência [`dio-agent`](https://github.com/digitalinnovationone/dio-agent) e utilizado no contexto de laboratório com o *Hermes*.

> **Aviso de Laboratório:** Todos os cenários, códigos de exemplo e análises deste repositório são voltados exclusivamente a fins educacionais e ambientes controlados de estudo/laboratório.

---

## Especialização do Agente (e Por Que Essa Abordagem)

O **GuardiAI** é especializado em **AppSec e análise estruturada de vulnerabilidades**. Em vez de entregar comandos ou respostas prontas de imediato, o agente foi estruturado via arquivos de instrução para:

1. Coletar o **contexto** do cenário ou código antes de propor ações.
2. Avaliar **impacto**, **probabilidade** e **severidade** de forma consistente.
3. Orientar a **correção segura e validação**, explicando os fundamentos e a técnica/risco associado.

---

## Arquivos Criados e Planejados no Projeto

* `skills/vulnerability-analysis/SKILL.md`: roteiro de análise de vulnerabilidades com regras defensivas, perguntas de contexto e avaliação de impacto, probabilidade e severidade.
* `skills/vulnerability-analysis/README.md`: documentação explicando a skill para leitura humana.
* `agent/knowledge/security-basics.md`: base conceitual com vulnerabilidade, ameaça, risco, tríade **CIA** (Confidencialidade, Integridade e Disponibilidade) e boas práticas defensivas.
* `agent/persona.md`: diretrizes de postura e tom do agente como mentor técnico defensivo.
* `AGENTS.md`: registro/tabela de skills para o agente identificar quando acionar a análise de vulnerabilidades.
* `app.py`: exemplo didático de login vulnerável a SQL Injection e sua correção com consulta parametrizada em ambiente controlado.

---

## Como Rodar no Harness e Evolução Escolhida

* **Execução no harness:** abra o terminal na **raiz da pasta do projeto** e rode o *Hermes* a partir dela para que o agente encontre corretamente `AGENTS.md`, `agent/persona.md`, `agent/knowledge/` e `skills/`.
* **Melhoria escolhida:** padronizar a saída da análise de vulnerabilidades sempre com **contexto, impacto, probabilidade, severidade e orientação de correção**, preparando o fluxo para revisão de alterações antes de produção (abordagem *DevSecOps*).

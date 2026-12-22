DIO Agent — Mentor de Cibersegurança (skill vulnerability-analysis)

Desafio de Projeto da DIO — trilha de Cibersegurança / AI Agents.

Este repositório parte do DIO Agent (rodado via Hermes) e o especializa como um mentor de AppSec: em vez de corrigir vulnerabilidades automaticamente, o agente passa a perguntar pelo contexto, avaliar impacto/probabilidade/severidade, citar a técnica no MITRE ATT&CK/CWE/OWASP e só então propor a correção — explicando o raciocínio em vez de só entregar a resposta pronta.

🧠 A especialização, e por quê

Um agente genérico, ao receber um código vulnerável, tende a corrigir direto, sem contexto. Isso é rápido, mas não ensina nada — e pode ser arriscado se aplicado sem entendimento em um ambiente real. A ideia aqui foi aproximar o agente do comportamento de um profissional de segurança revisando um Pull Request: ele pergunta antes de agir, explica o porquê, e estrutura a análise de forma consistente (impacto / probabilidade / severidade / correção), o que facilita comparar vulnerabilidades diferentes ao longo do tempo.

📁 Arquivos criados/alterados
Arquivo	O que é
skills/vulnerability-analysis/SKILL.md	Roteiro que o agente segue: regras defensivas, estrutura da análise, quando não usar a skill
skills/vulnerability-analysis/README.md	Explicação da skill para humanos
agent/knowledge/security-basics.md	Conceitos fundamentais: vulnerabilidade, ameaça, risco, tríade CIA, tabela de severidade, OWASP/CWE de referência
agent/persona-trecho.md	Trecho a ser adicionado ao agent/persona.md do repositório base, com o "Modo Mentor de Cibersegurança"
AGENTS-linha.md	Linha a ser adicionada na tabela de skills do AGENTS.md do repositório base
lab/app.py	App de teste com login vulnerável a SQL Injection
lab/app_corrigido.py	Mesmo app, corrigido com consulta parametrizada
lab/ANALISE-EXEMPLO.md	Exemplo de análise estruturada que o agente especializado produz
images/	Prints da análise real conduzida pelo agente

⚠️ Os arquivos agent/persona-trecho.md e AGENTS-linha.md são trechos para colar nos arquivos já existentes agent/persona.md e AGENTS.md do repositório base dio-agent — e não substitutos completos desses arquivos.

▶️ Como rodar o agente (Hermes)
Clone o repositório base: git clone https://github.com/digitalinnovationone/dio-agent
Instale o Hermes seguindo a documentação indicada no README do repositório base.
Copie os arquivos deste repositório para dentro da pasta do dio-agent clonado:
skills/vulnerability-analysis/ → para dio-agent/skills/
agent/knowledge/security-basics.md → para dio-agent/agent/knowledge/
Cole o conteúdo de agent/persona-trecho.md ao final do dio-agent/agent/persona.md
Adicione a linha de AGENTS-linha.md na tabela de skills do dio-agent/AGENTS.md
Abra o terminal dentro da pasta do projeto (dio-agent) e rode o Hermes a partir dali — se abrir em outro diretório, o agente não encontra os arquivos de skill/conhecimento.
Em outro terminal, rode o laboratório de teste: cd lab && pip install flask && python app.py
Converse com o agente pedindo a análise do lab/app.py como especialista em AppSec.
🧪 Melhoria escolhida

Preencher: qual das "Ideias para Evoluir" você escolheu — ex. skill de testes de segurança, skill de trilha de estudos, formato padronizado de saída, integração no fluxo de DevSecOps — e como ela foi implementada.

📸 Evidências

Prints da análise do app.py pelo agente, incluindo as perguntas de contexto que ele faz antes de sugerir qualquer correção, estão em /images. Opcionalmente, inclua também a mesma pergunta feita a um chat genérico (sem a skill), para comparação.

🎓 O que eu aprendi

Preencher após concluir: o que entendeu sobre como especializar um agente só com arquivos Markdown, sem treinar modelo; dificuldades em deixar o SKILL.md claro o suficiente para o agente seguir o processo corretamente; percepções sobre SQL Injection e consultas parametrizadas.

Projeto desenvolvido como parte da trilha Segurança Cibernética / AI Agents da DIO.

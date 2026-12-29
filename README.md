GuardAI (Dio-agent)

Um agente de Inteligência Artificial é um sistema desenvolvido para compreender solicitações, tomar decisões, utilizar ferramentas e executar tarefas para alcançar determinados objetivos.

Diferentemente de um chatbot tradicional, um agente pode realizar ações, consultar informações externas e executar procedimentos com maior autonomia.

Arquivos modificados

para evoluir o agente requer modificações em alguns arquivos, que são lidos quando adicionados ao arquivo AGENTS.md 

Agents.md:

O arquivo AGENTS.md tem como finalidade definir instruções, regras, comportamentos e diretrizes que um agente de Inteligência Artificial deve seguir ao executar tarefas.

Ele funciona como um manual de instruções para o agente, permitindo que a IA compreenda como deve trabalhar dentro de determinado projeto.

Um harness compatível com agents.md leem o arquivo imediatamente ao abrir o projeto, no mesmo, é vinculado o caminho de outros arquivos editados ou criados para aprimorar as funcionalidades do agente.

No arquivo em questão, foi adicionado a habilidade Security Skills, voltado para a segurança da informação e analise de vulnerabilidades.

persona.md
Diferente de AGENTS.md, o arquivo PERSONA.md tem como finalidade definir a identidade, a personalidade, o estilo de comunicação e o comportamento de um agente de Inteligência Artificial.

Ele funciona como um documento que descreve quem o agente é, como deve se comunicar e qual postura deve adotar ao interagir com o usuário.

Neste arquivo, foi adicionado a personalização de um especialista em segurança, para que o agente se comporte como um mentor para o estudante.

Arquivos Criados

SKILL.md
O arquivo SKILL.md tem como finalidade definir uma habilidade especifica que um agente de Inteligência Artificial pode utilizar para executar determinadas tarefas.

Ele funciona como um manual de procedimentos, contendo instruções, regras, etapas e orientações para que o agente execute uma atividade específica.

Arquivo Criado:

Dentro da pasta vulnerability-analysis no arquivo criado como SKILL.md, foi adicionada a habilidade de encontrar vulnerabilidades em servidores e aplicativos, auxiliar no reconhecimento de aplicações e suas falhas, possibilidade de exploração e correções.

assim como persona.md e agents.md, o SKILL.md funciona como um módulo, cada um com finalidades distintas.

README.MD

O arquivo README.md tem como finalidade documentar um projeto de agente de Inteligência Artificial, explicando o que ele faz, como funciona, como instalar, configurar e utilizar suas funcionalidades.

Ele funciona como um manual de apresentação e utilização do projeto, destinado principalmente aos desenvolvedores, administradores e usuários.

Na ocasião, ele funciona como um documento para explicar aos usuários as funcionalidades de SKILL.MD

Security-basics

Criado dentro da pasta knowledge o arquivo security-basics tem a finalidade de consulta de conhecimentos básicos para uso do agente.

os conceitos de integridade, confidencialidade, disponibilidade, e boas praticas estão contextualizadas nesse arquivo.

A pasta knowledge representa a base de conhecimento consultável de um agente de IA.

Arquivo app.py

O arquivo app.py foi criado para testar a eficácia do agente para analise de aplicativos contendo a linguagem python, dentre eles, a vulnerabilidade de injeção de SQL(sql injection). A vulnerabilidade foi encontrada e corrigida, contida no arquivo app copy.py para comparação.

Foi feito também um teste de sugestão para iniciantes de como explorar um servidor ubuntu, e fazer uma analise do arquivo SKILL.md de como o agente poderia melhorar as próprias habilidades. foram usados o hermes pelo vscode, e gemini através do google antigravity, Ambos trazendo sugestões distintas, como consta nos prints de imagens armazenados no GitHub.

Conclusão

Um agente de Inteligência Artificial é um sistema desenvolvido para compreender solicitações, tomar decisões, utilizar ferramentas e executar tarefas para alcançar determinados objetivos.

Os arquivos AGENTS.md, PERSONA.md, SKILL.md e README.md, juntamente com diretórios como knowledge ajudam a organizar de forma modular a evolução do próprio agente através desses componentes.



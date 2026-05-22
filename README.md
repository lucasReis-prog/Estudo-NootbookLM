# 📊 Projeto de Análise de Dados com IA

Projeto focado em estudos e aplicações de Análise de Dados utilizando Inteligência Artificial para extração de insights, automação e visualização de informações.

---

## Objetivo

Este projeto tem como objetivo:

- Aprender técnicas de análise de dados
- Utilizar IA para automatizar processos
- Explorar dados reais
- Criar dashboards e relatórios
- Desenvolver projetos para portfólio profissional

---

## Estrutura do Projeto

```bash
dados/
notebooks/
relatorios/
graficos/
modelos/
README.md

---

## Vídeos ULtilizados

https://youtu.be/Sk3y5yhpiaQ?si=ThvtY9VkmqTEgYPa
https://youtu.be/wxD8MaD0xXk?si=Dk3gSrfqjVvEe9Ek
https://youtu.be/xGTEEqxVkBY?si=NJ9FuuLutEsT43ik

---

## Fontes PDF

https://towardsdatascience.com?utm_source=chatgpt.com
https://www.kaggle.com?utm_source=chatgpt.com
https://www.datacamp.com?utm_source=chatgpt.com
https://ai.google?utm_source=chatgpt.com
https://learn.microsoft.com/training/browse/?roles=data-analyst&utm_source=chatgpt.com

---

## Engenharia de Prompts e "Cicatrizes"

Como a IA está transformando o papel do analista de dados?

A IA não vai substituir o analista de dados, mas eliminará o profissional puramente técnico que apenas executa relatórios
A IA está assumindo tarefas repetitivas, como a limpeza de dados, criação de consultas em SQL e as primeiras versões de painéis
Isso permite uma transição da análise descritiva (explicar o passado) para a análise preditiva e prescritiva (antecipar o futuro e sugerir ações)
O novo foco do "Analista de Dados 2.0" passa a ser o pensamento crítico, a compreensão do contexto de negócios, a criação de narrativas persuasivas (storytelling com dados) e a habilidade    de criar prompts estruturados ou agentes para interagir com a IA e resolver problemas reais da empresa

Referências:
Vídeo: "Analista de Dados Está com os Dias Contados? O Impacto Real da IA no Mercado"
Vídeo: "Tendências de Análise de Dados para 2026"
Artigo: "AI in Business Intelligence- The 2026 Roadmap to Data Dominance"


Quais são os riscos de 'alucinação' na análise de dados?

 As alucinações ocorrem quando a inteligência artificial gera resultados que se desviam significativamente da realidade ou do contexto esperado, apresentando esses erros com extrema confiança e sem avisar o usuário de que falhou
Na análise de dados, o maior risco é que lógicas quebradas ou dados inventados sejam usados por líderes para orientar o gerenciamento de riscos, a alocação de recursos e as decisões estratégicas, podendo resultar em ações financeiramente destrutivas para a empresa
Além disso, se a precisão e a veracidade dos dados não puderem ser garantidas, os relatórios perdem toda a sua validade
Existe também o perigo da "confiança cega", onde os usuários podem não aplicar o senso crítico, aceitando a saída da IA como uma verdade absoluta

Referências:
Vídeo "Analista de Dados Está com os Dias Contados?" (Hashtag Treinamentos): Cita como a IA gera informações com lógica quebrada parecendo super segura
Artigo "Artificial Intelligence in Data Analytics" (Lund University): Detalha o fenômeno das alucinações, o comprometimento da confiabilidade dos insights analíticos e a necessidade de senso crítico

Como implementar guardrails eficazes para evitar erros da IA?

 Para evitar que as alucinações causem danos, é necessário implementar guardrails, que funcionam como camadas de segurança desenhadas para interceptar e gerenciar as entradas (inputs) e saídas (outputs) da IA
 As principais estratégias incluem:
Controle de Input e Output: Definir regras rígidas para impedir o compartilhamento de dados confidenciais e forçar a IA a responder em formatos estruturados e previsíveis, como arquivos JSON
Frameworks Especializados: Em vez de fazer bloqueios manuais complexos, utilizar ferramentas dedicadas à segurança, como o NeMo Guardrails (Nvidia), Guardrails AI e Arena (Hugging Face), além de moderações nativas como o OpenAI Moderation
Geração Fundamentada (RAG): Conectar o modelo de IA exclusivamente a bibliotecas de conteúdos e dados validados da própria empresa. A IA usa sua "inteligência" para ler esses dados específicos, mas é bloqueada de usar seu próprio treinamento global para inventar respostas, reduzindo drasticamente as alucinações
Humanos no Ciclo (Human-in-the-loop): Manter a revisão e validação humana contínua para mitigar vieses, garantir a precisão e aplicar o contexto real de negócios que a máquina não possui

Referências:
Vídeo "Agentes de IA" (Dicionário do Programador): Explica a interceptação de inputs/outputs, o uso do formato JSON e as ferramentas de mercado como o NeMo Guardrails
Artigo "AI in Business Intelligence" (Codiant): Apresenta a arquitetura de "grounded generation" (Geração Fundamentada) para plugar a IA aos dados validados da empresa e prevenir alucinações corporativas
Artigo "Best AI Tools for Data Visualization" (ThoughtSpot): Reforça a necessidade de controles baseados na revisão humana (Human-in-the-loop)

---

Dificuldades: Durante as perguntas ele teve dificuldade de conclusão de pensamento muitas das vezes a IA acabava começando algo e não terminava deixando o raciocínio incompleto.

## Miniguia de Estudo

📚 Resumos Estruturados do Assunto
1. A Evolução do Profissional: O Analista de Dados 2.0 A IA não decreta o fim da profissão de analista de dados, mas impulsiona uma mudança radical em seu escopo
As ferramentas de IA assumem o trabalho pesado e repetitivo, como a limpeza de dados, formatação e a escrita de códigos e consultas (como SQL e Python)
Com isso, surge o "Analista de Dados 2.0", um profissional que atua como parceiro estratégico de negócios
O seu verdadeiro valor agora reside no pensamento crítico (saber fazer as perguntas certas), na compreensão do contexto de negócios (dados do mundo real que a IA não acessa) e no storytelling com dados (a capacidade de convencer a liderança com narrativas visuais e acionáveis)

2. Integração e Gestão de Dados Modernas Lidar com o imenso volume de dados (Big Data) exige novas arquiteturas e tecnologias. O processamento em tempo real (streaming data) tornou-se 
essencial, utilizando plataformas como Apache Kafka (para ingestão de eventos) e Apache Flink (para processamento contínuo) para garantir latências na casa dos milissegundos
Para organizar esses dados, três abordagens modernas se destacam: a Data Virtualization (acesso em tempo real sem movimentar os dados), o Data Mesh (gestão descentralizada por domínios de negócios) e o Data Fabric (um ecossistema unificado automatizado pela IA)

3. Dos Relatórios do Passado para a Previsão do Futuro Historicamente, o Business Intelligence (BI) tradicional focava na análise descritiva e diagnóstica, ou seja, em explicar o que havia acontecido e por quê A IA eleva o nível do BI ao introduzir e escalar a análise preditiva (prever resultados futuros com base em tendências históricas) e a análise prescritiva (recomendar as melhores ações e decisões de negócio)
Além disso, a IA permite interações em linguagem natural (NLP), onde usuários podem "conversar" com os dados para gerar visualizações instantâneas

4. Agentes de IA, Segurança e Ética Uma forte tendência de mercado é a automação por meio de Agentes de IA, que são softwares capazes de planejar, executar tarefas e utilizar "ferramentas"
 (como APIs) e memórias (curto e longo prazo) de forma autônoma
No entanto, a IA carrega riscos severos, como as alucinações (respostas erradas apresentadas com extrema confiança) e vieses nos dados
Para mitigar esses riscos, é obrigatória a implementação de guardrails (camadas de segurança em entradas e saídas), de frameworks corporativos com dados isolados (Grounded Generation/RAG), além da fundamental revisão humana contínua (human-in-the-loop)

--------------------------------------------------------------------------------
📖 Glossário: Principais Conceitos Aprendidos
Agente de IA (AI Agent): Software que não apenas processa informações, mas age de forma autônoma tomando decisões, planejando passos, acessando ferramentas externas (APIs) e utilizando memória para realizar tarefas complexas

Alucinação de IA: Fenômeno no qual modelos de IA geram respostas imprecisas, incoerentes ou falsas, desviando-se consideravelmente da realidade, mas apresentando os resultados com extrema confiança

Análise Descritiva e Diagnóstica: O estudo de dados históricos para entender "o que aconteceu" (descritiva) e "por que aconteceu" (diagnóstica)

Análise Preditiva: Utilização de algoritmos estatísticos e machine learning para analisar padrões e prever "o que vai acontecer no futuro"

Análise Prescritiva: Nível analítico mais avançado em que a IA utiliza dados e modelos de otimização para recomendar ativamente "o que deve ser feito"

Data Fabric: Arquitetura de dados unificada que integra informações em ambientes locais e em nuvem, utilizando automação por IA para facilitar a governança, descoberta e o acesso aos dados em tempo real

Data Mesh: Abordagem descentralizada de gerenciamento de dados, na qual equipes específicas de cada domínio do negócio se tornam proprietárias e responsáveis pela manutenção de seus próprios dados

Data Virtualization: Tecnologia que integra e permite o acesso aos dados de diversas fontes em tempo real, sem a necessidade de replicá-los ou movê-los fisicamente

Grounded Generation (RAG): Método em que o motor lógico de um LLM é conectado exclusivamente a uma biblioteca de documentos verificados da própria empresa para basear suas respostas, evitando alucinações baseadas no treinamento global do modelo

Guardrails: Camadas e regras de segurança implementadas para monitorar, restringir e formatar as entradas (inputs) e saídas (outputs) de um modelo de IA

Human-in-the-loop: Prática de manter o ser humano envolvido no ciclo de decisão e aprovação da IA, garantindo precisão, contexto real de negócios e mitigação de riscos

Storytelling com Dados: A habilidade de construir narrativas claras, visuais e persuasivas a partir de números, permitindo que líderes de negócio tomem decisões assertivas baseadas no contexto e nos impactos gerados pela análise

Streaming Data Processing (Processamento em Fluxo): Capacidade de analisar e extrair insights de fluxos contínuos de dados à medida que são gerados (geralmente usando Apache Kafka e Flink), viabilizando decisões em frações de segundo


--------------------------------------------------------------------------------
📝 Prompts Reutilizáveis para Futuras Revisões

Prompt 1: Revisão Técnica de Arquitetura de Dados

"Atue como um Arquiteto de Dados Sênior. Estou estudando infraestruturas de dados modernas que suportam IA em tempo real. Por favor, explique-me as diferenças fundamentais entre Data Virtualization, Data Mesh e Data Fabric. Em seguida, crie um cenário prático (por exemplo, em uma rede de varejo) mostrando qual dessas três arquiteturas seria a mais adequada para integrar os estoques das lojas físicas com as vendas online. Faça-me uma pergunta no final para testar meu entendimento."

Prompt 2: Simulação de Guardrails e Segurança

"Atue como um Especialista em Segurança de IA (AI Safety Engineer). Eu preciso entender melhor como implementar 'Guardrails' para evitar alucinações e vazamento de dados em um assistente de IA corporativo que acessa bancos de dados de RH. Liste 3 regras de input e 3 regras de output que devemos configurar. Em seguida, explique o conceito de 'Grounded Generation' de forma didática. Encerre com um pequeno quiz de 2 perguntas de múltipla escolha sobre o que você explicou."

Prompt 3: Prática do "Analista de Dados 2.0"

"Atue como um Gestor (C-Level) exigente de uma empresa de logística. Como analista de dados, eu acabei de notar pelos dados que nossas entregas estão atrasando 15% a mais às sextas-feiras, porém, eu sei pelo contexto de negócios (conversando com a equipe de campo) que o motivo não está nos dados, e sim porque a prefeitura mudou as regras de trânsito em uma rota principal. Me ajude a treinar meu 'Storytelling de Dados'. Peça que eu estruture uma narrativa de 3 parágrafos para você, e em seguida critique a minha resposta avaliando minha capacidade de unir dados, contexto e solução."

Prompt 4: Teste Rápido de Conceitos (Flashcards interativos)

"Atue como um tutor de estudos de Business Intelligence e IA. Gostaria de revisar os 4 tipos principais de análise: Descritiva, Diagnóstica, Preditiva e Prescritiva. Quero que você me dê um exemplo isolado e aleatório do mundo real a cada turno (por exemplo: 'um sistema que recomenda comprar mais estoque porque previu uma tempestade'), e eu terei que responder qual é o tipo de análise correspondente. Após minha resposta, corrija-me se necessário e mande o próximo exemplo. Diga 'Pronto!' para começarmos."

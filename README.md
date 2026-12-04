<div align="center">

<a href="https://www.linkedin.com/in/matheus-pereira-lopes/"><img src="assets/hero.svg" width="100%" alt="Matheus Pereira Lopes de Morais — Senior AI Engineer na Versatec e Founder da ApotheoSys"></a>

<br/>

<a href="https://github.com/matheusplm/apotheosys-ide/releases/latest"><img src="https://img.shields.io/github/v/release/matheusplm/apotheosys-ide?style=for-the-badge&label=Apotheosys%20IDE&color=2EE6D6&labelColor=1C1830" alt="Apotheosys IDE, última versão"/></a>
<a href="https://www.linkedin.com/in/matheus-pereira-lopes/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://www.apotheosys.com.br/"><img src="https://img.shields.io/badge/ApotheoSys-1C1830?style=for-the-badge&logoColor=white" alt="ApotheoSys"/></a>
<a href="https://www.potinhodigital.com.br/"><img src="https://img.shields.io/badge/Potinho_Digital-B8392C?style=for-the-badge" alt="Potinho Digital"/></a>
<a href="https://matheusplm-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portf%C3%B3lio-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfólio"/></a>
<a href="mailto:matheusplmorais@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

</div>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-ide-dark.svg">
  <img src="assets/h-ide-light.svg" width="100%" alt="Apotheosys IDE">
</picture>

<a href="https://github.com/matheusplm/apotheosys-ide"><img src="assets/ide.svg" width="100%" alt="Apotheosys IDE v2.14.0: Claude, Gemini e GPT trabalhando juntos como uma IA só, dentro do seu editor. Roteador entre IAs, orquestrador que planeja e distribui para agentes, várias contas por IA com troca automática no limite, navegador controlado pela IA e desfazer turno. Windows, Linux e extensão para VS Code."></a>

<p align="center"><a href="https://github.com/matheusplm/apotheosys-ide/releases/latest"><b>Baixar a última versão ↗</b></a> · <a href="https://github.com/matheusplm/apotheosys-ide">código e documentação</a> · <a href="https://github.com/matheusplm/apotheosys-ide/releases">changelog</a></p>

<!-- IDE-CHANGELOG:START -->
<details>
<summary><b>O que mudou na v2.14.0</b></summary>

**Cota do GPT visível e agentes GPT com orçamento: bem menos token gasto à toa**
- A cota do ChatGPT aparece no painel de uso: janela de 5h, semana e plano, lidas direto do Codex. Antes o GPT ficava "sem leitura" e o Apotheosys só descobria que a cota tinha acabado quando dava erro. Agora uma trava falsa de "GPT sem cota" cai sozinha quando a leitura mostra cota sobrando.
- O "5h %" ao lado do botão de enviar mostra a cota da IA que está respondendo, com o nome dela. Antes era sempre a do Claude, mesmo com o Codex respondendo e o Claude desligado.
- O uso por modelo mostra o modelo GPT de verdade (ex.: `gpt-6.2-sol`), em vez de juntar tudo como "codex".
- O contexto do Codex mostra o tamanho real da conversa. Antes ele somava todos os passos do turno, parecia sempre perto do limite e fazia o Apotheosys renovar a sessão quase a cada mensagem, jogando o cache fora.
- Agentes GPT (`ask_gpt`) agora respeitam o orçamento de passos, contexto e tempo (`apotheosys.agents.budget.*`), como os do Claude. Passou do orçamento, o agente para e entrega um resumo do que já fez e do que faltou. Antes ele podia rodar até 60 minutos sem limite de passos, e uma revisão com vários agentes chegava a dezenas de milhões de tokens.
- Agente GPT com conversa grande (mais de 60 mil tokens) não é mais continuado: a próxima chamada começa limpa, porque cada passo de uma sessão grande reenviava o histórico inteiro.
- O pedido aos agentes GPT pede para ficar no escopo da tarefa (buscar o trecho em vez de abrir o arquivo inteiro), e não mais para "investigar o que mais precisar".
- Com uma única IA ajudante, o orquestrador abre no máximo 2 frentes em vez de 2 a 4, porque todas saem da mesma cota. Agente que voltou com erro ou parou no orçamento não é relançado com a tarefa inteira.
- O Codex que responde "thread/resume failed: list_turns is not supported yet" não trava mais a conversa: o Apotheosys abre uma sessão nova com o histórico e segue.
- Botão Instalar funciona sem ser administrador. O Claude Code agora é instalado de verdade, pelo instalador oficial que grava na pasta do usuário; antes o botão só abria o site. O Codex, se o npm não tiver permissão na pasta global (Linux/WSL sem sudo), é instalado em `~/.local`. Se ainda assim falhar, o aviso mostra o comando certo, com um botão para copiar.
- "Suas IAs" diz com clareza o que falta: "Falta instalar o Claude Code (programa de terminal do Claude)", em vez de "Claude Code não encontrado".
- Conectado ao WSL (ou SSH), o aviso de versão nova oferece "Atualizar agora" com a extensão (.vsix), que é o que roda lá. Antes ele oferecia o pacote da IDE para Linux, que não atualizava nada.
- O gasto por conversa mostra quanto foi "novo" e quanto veio do cache. O cache sai bem mais barato na cota, então o número grande nem sempre quer dizer cota gasta.

<p><a href="https://github.com/matheusplm/apotheosys-ide/releases/tag/v2.14.0">Notas completas da v2.14.0 ↗</a> · <a href="https://github.com/matheusplm/apotheosys-ide/releases">todas as versões ↗</a></p>

</details>
<!-- IDE-CHANGELOG:END -->

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-about-dark.svg">
  <img src="assets/h-about-light.svg" width="100%" alt="Sobre">
</picture>

<img src="assets/about.svg" width="100%" alt="IA não é uma camada a mais no produto. É engenharia de software aplicada a novas formas de interação, automação e decisão. Revisão criteriosa, segurança e custo, código para o próximo dev.">

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-now-dark.svg">
  <img src="assets/h-now-light.svg" width="100%" alt="Agora">
</picture>

<img src="assets/now.svg" width="100%" alt="Agora: Senior AI Engineer na Versatec, Founder da ApotheoSys e pós em IA e Machine Learning na PUC Minas">

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-ailab-dark.svg">
  <img src="assets/h-ailab-light.svg" width="100%" alt="Laboratório de IA">
</picture>

<img src="assets/ailab-v2.svg" width="100%" alt="Arquitetura multiagente com orquestrador e agentes em containers Docker; revisão de PR com IA; RAG com pgvector; chatbots generativos; automação documental com DocuSign e notas fiscais">

<img src="assets/rag-flow-v2.svg" width="100%" alt="Pipeline de RAG completo: ingestão com chunking, embeddings e pgvector; recuperação com guardrail de entrada, busca vetorial e re-ranking; geração com guardrail de saída, citações e LLM Evals">

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-potinho-dark.svg">
  <img src="assets/h-potinho-light.svg" width="100%" alt="Potinho Digital">
</picture>

<a href="https://www.potinhodigital.com.br/"><img src="assets/potinho.svg" width="100%" alt="Potinho Digital: escreva bilhetes, entregue um por dia. No ar na web e no Android. Um produto ApotheoSys"></a>

<img src="assets/potinho-arch.svg" width="100%" alt="Arquitetura do Potinho: React na Vercel, AWS Lambda, DynamoDB multi-tenant, OAuth, notificações por eventos e CI/CD com GitHub Actions">

<p align="center"><a href="https://www.potinhodigital.com.br/"><b>Abrir o Potinho Digital ↗</b></a> · <a href="https://play.google.com/store/apps/details?id=br.com.potinhodigital.app"><b>App na Play Store ↗</b></a> · <a href="https://www.linkedin.com/showcase/potinho-digital/">página no LinkedIn</a></p>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-apotheosys-dark.svg">
  <img src="assets/h-apotheosys-light.svg" width="100%" alt="ApotheoSys">
</picture>

<a href="https://www.apotheosys.com.br/"><img src="assets/apotheosys.svg" width="100%" alt="ApotheoSys: software sob medida que dá gosto de usar"></a>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-work-dark.svg">
  <img src="assets/h-work-light.svg" width="100%" alt="Track record">
</picture>

<img src="assets/work.svg" width="100%" alt="Ticketing internacional serverless, plataforma EAD Doctum, automação BPMN, design system React, modernização .NET e mais de 20 projetos freelance">

<p align="center"><sub>A maior parte dos projetos corporativos e de clientes é privada, então o código não está público.</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-stack-dark.svg">
  <img src="assets/h-stack-light.svg" width="100%" alt="Stack">
</picture>

<img src="assets/stack.svg" width="100%" alt="Stack: LangChain, LangGraph, LlamaIndex, Semantic Kernel, MCP, RAG, pgvector, Python, Node.js, TypeScript, React, Next.js, PostgreSQL, DynamoDB, AWS, Docker, GitHub Actions">

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-certs-dark.svg">
  <img src="assets/h-certs-light.svg" width="100%" alt="Certificações">
</picture>

<img src="assets/certs.svg" width="100%" alt="AWS Agentic AI, AWS Serverless, Claude 101 e Pré-MBA em IA; em construção: pós em IA na PUC Minas e trilha de certificações Anthropic">

<p align="center">
  <a href="https://www.credly.com/badges/76f0e736-3b60-4261-a32a-0b0e9e62eaee">Verificar AWS Agentic AI</a> ·
  <a href="https://www.credly.com/badges/baecd58f-1958-4ce6-afa3-5aad7ea9b1d9">Verificar AWS Serverless</a> ·
  <a href="https://academy.claude.com/verify/9605b3fcaa37713fcd40fd810498bdee">Verificar Claude 101</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-journey-dark.svg">
  <img src="assets/h-journey-light.svg" width="100%" alt="Trajetória">
</picture>

<img src="assets/journey.svg" width="100%" alt="Trajetória em git log: Ciência da Computação, freelance, Flux Softwares, Vetta, pós em IA, ApotheoSys e Senior AI Engineer na Versatec">

<br/><br/>

<a href="https://www.linkedin.com/in/matheus-pereira-lopes/"><img src="assets/footer.svg" width="100%" alt="Partiu pra cima."></a>

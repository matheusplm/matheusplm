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

<a href="https://github.com/matheusplm/apotheosys-ide"><img src="assets/ide.svg" width="100%" alt="Apotheosys IDE v2.14.1: Claude, Gemini e GPT trabalhando juntos como uma IA só, dentro do seu editor. Roteador entre IAs, orquestrador que planeja e distribui para agentes, várias contas por IA com troca automática no limite, navegador controlado pela IA e desfazer turno. Windows, Linux e extensão para VS Code."></a>

<p align="center"><a href="https://github.com/matheusplm/apotheosys-ide/releases/latest"><b>Baixar a última versão ↗</b></a> · <a href="https://github.com/matheusplm/apotheosys-ide">código e documentação</a> · <a href="https://github.com/matheusplm/apotheosys-ide/releases">changelog</a></p>

<!-- IDE-CHANGELOG:START -->
<details>
<summary><b>O que mudou na v2.14.1</b></summary>

**Contribuição:** Gabriel (@devGabrielCosta), [PR #1](https://github.com/matheusplm/apotheosys-ide/pull/1). Inclui:
- GPT pelo Codex nativo;
- agentes do GPT visíveis;
- chats em paralelo, com pausa e retomada;
- limites de modelos por provedor;
- credenciais autorizadas no chat;
- correções para Windows e WSL.

- Aba **Modelos** nas configurações do chat: permite restringir modelos e níveis de raciocínio por provedor (Claude, GPT/Codex e Gemini/outros via Antigravity) a partir do catálogo registrado, com atualização da lista, salvar em lote e descartar o rascunho. Por exemplo: Luna somente xhigh/max, Sol low/medium e Astra bloqueado. Provedores sem descoberta dinâmica usam o catálogo conhecido pela extensão, sem inventar esforços não anunciados.
- A lista permitida vale para seleção manual, orquestrador automático, fallback, escalonamento, pontes e tarefas internas. Modelos novos ficam bloqueados quando o provedor está restrito; nenhum modelo ou esforço permitido resulta em bloqueio claro, sem usar o padrão oculto do CLI. A configuração `models.policy` é de máquina, desligada por padrão, e mudanças salvas aguardam o fim do turno ativo.
- Com restrições em um provedor, a delegação usa as pontes validadas do Apotheosys, inclusive para a própria IA. Lançadores nativos de subagentes desse provedor são desabilitados nas execuções controladas para evitar escolhas fora da lista. Não é um bloqueio global de outros aplicativos/CLIs iniciados fora do Apotheosys.

- Opção `security.allowChatCredentials`, desligada por padrão, permite usar credenciais fornecidas pelo usuário no chat para autenticação na demanda e no destino autorizados, sem exigir o cofre. Disponível em Acesso → Credenciais; propaga a permissão ao navegador e às pontes e atualiza a orientação de sessões retomadas. Desligar revoga a permissão nos pedidos seguintes. Credenciais literais em variáveis de ambiente de secure_exec são mascaradas na saída, sem cadastro persistente no cofre.

- A árvore acompanha agentes nativos do Codex no chat direto e via ask_gpt: pai/filhos, nome, modelo real quando informado, andamento, conclusão, erro e interrupção. O histórico preserva a árvore ao reabrir. A telemetria usa os eventos nativos e os registros dos filhos da própria thread; não mistura outras conversas nem soma telemetria aos recibos de tokens.
- O prompt orienta o Codex a dividir tarefas substanciais em frentes independentes com escopos e arquivos separados, aguardar os agentes e consolidar. A escolha de outro modelo usa sessão sem herdar o histórico completo quando suportado. Tarefas pequenas continuam diretas.
- Chamadas GPT simultâneas não retomam a mesma thread em uso.

- Cada chat oferece Pausar execução / Continuar execução. A pausa interrompe o turno, guarda pedido e fila local e conserva o progresso no histórico; a retomada fica disponível após reabrir/recarregar a conversa. Não congela processos no meio de um comando e não cancela outros chats.

- A fila do projeto executa cada aba na sessão da própria conversa. Restauração de histórico antigo recupera pedidos e respostas pelos eventos visíveis e reconstrói um Livro separado, preservando os arquivos originais e evitando retomar threads compartilhadas. Pedidos remotos sem contexto isolado falham explicitamente em vez de usar a conversa de outra janela.

_…continua nas notas completas da release._

<p><a href="https://github.com/matheusplm/apotheosys-ide/releases/tag/v2.14.1">Notas completas da v2.14.1 ↗</a> · <a href="https://github.com/matheusplm/apotheosys-ide/releases">todas as versões ↗</a></p>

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

# [NOME DA INSTITUIÇÃO]

**Estudante:** [PREENCHER NOME COMPLETO]  
**Turma:** [PREENCHER]  
**Disciplina:** [PREENCHER]  
**Professor:** [PREENCHER]  
**Projeto:** Sistema de Controle de Frotas  
**Cidade e data:** [PREENCHER]

# Relatório Técnico — Sistema de Controle de Frotas

## Sumário

1. Introdução  
2. Planejamento do projeto  
3. Tecnologias utilizadas  
4. Banco de dados  
5. Desenvolvimento do back-end  
6. Autenticação e segurança  
7. Desenvolvimento do front-end  
8. Integração do sistema  
9. Testes e validação  
10. Análise crítica e possibilidades de melhoria  
11. Conclusão  
12. Referências

*Atualize a numeração das páginas após transferir o conteúdo para o editor de texto e inserir as capturas.*

## 1. Introdução

### Contextualização do projeto

Este relatório apresenta o planejamento, o desenvolvimento e o funcionamento do Sistema de Controle de Frotas, uma aplicação web acadêmica criada para organizar ocorrências diárias de transporte de uma pequena frota empresarial. O sistema foi desenvolvido a partir de um processo no qual os condutores registram as viagens em folhas de papel. Em outro momento, a equipe administrativa precisa transferir os dados dessas folhas para uma planilha eletrônica. Assim, uma mesma informação é preenchida mais de uma vez e fica distribuída em documentos diferentes.

A folha tomada como referência reúne dados essenciais para identificar uma viagem e compreender o que aconteceu nela: data, veículo, condutor, passageiros, horário de saída, horário de chegada, quilometragem inicial e final, setor e itinerário. O condutor também assina o registro. Quando essas informações estão primeiro no papel e depois numa planilha, a equipe precisa localizar o documento correto, interpretar a escrita e repetir o preenchimento. Esse processo pode consumir tempo e dificulta a consulta de ocorrências antigas.

O projeto procura centralizar essas informações em um sistema web. O condutor registra a viagem diretamente na aplicação, e os dados persistidos podem ser consultados pela equipe autorizada. A partir do mesmo registro, o sistema permite gerar documentos e exportar informações. O uso do protótipo não pressupõe eliminar imediatamente o papel: durante a validação acadêmica, o documento físico pode continuar sendo mantido como referência.

### Problema, justificativa e objetivos

O problema que orienta o projeto é a duplicidade de registro e a dificuldade de organizar os dados das viagens. A justificativa para a solução é que um registro digital estruturado pode reduzir a redigitação e facilitar consultas posteriores, desde que represente o fluxo real e preserve informações necessárias para a administração.

O objetivo geral é desenvolver um sistema web para registrar, acompanhar e consultar viagens de uma frota, integrando uma interface de usuário, uma API e um banco de dados relacional. Entre os objetivos específicos estão permitir cadastro e aprovação de usuários; controlar permissões por perfil; registrar saída e chegada; calcular a distância com base nas quilometragens; exigir assinatura do condutor para concluir uma ocorrência; manter histórico pesquisável; e gerar PDF, impressão e planilha Excel.

O público-alvo é formado por condutores, usuários de consulta e administradores. O condutor registra e acompanha suas próprias viagens. O usuário de consulta pode pesquisar e visualizar ocorrências e documentos, mas não alterar os dados. O administrador aprova condutores e gerencia usuários, veículos e setores, além de poder propor correções para viagens concluídas. Cada perfil corresponde a responsabilidades diferentes no processo.

> **Imagem sugerida:** inserir uma captura da página inicial de login e cadastro. Abra o sistema local antes da autenticação. Oculte nomes, e-mails ou qualquer dado pessoal que apareça.

## 2. Planejamento do projeto

### Descrição da solução

O sistema foi planejado para acompanhar uma viagem desde sua abertura até sua conclusão. No início, o condutor seleciona um veículo e um setor cadastrados, informa os dados da saída, a quilometragem inicial e o itinerário. Também pode informar passageiros, mas esse preenchimento é opcional. Ao retornar, registra a data e o horário de chegada e a quilometragem final. O sistema calcula a distância e solicita a assinatura para concluir a ocorrência.

Além do fluxo de viagem, a solução oferece uma área administrativa para gerenciar os cadastros que dão suporte às operações. Veículos podem ser criados, consultados, editados, desativados e arquivados. Setores podem ser cadastrados, consultados e editados. O administrador também aprova condutores e administra perfis de usuários. O histórico de ocorrências oferece pesquisa, filtros e paginação. O dashboard reúne indicadores e viagens recentes, enquanto os serviços de documento produzem PDF, impressão e exportação Excel.

As correções administrativas formam um fluxo específico. Uma ocorrência concluída não é alterada diretamente sem justificativa. O administrador propõe os novos dados e assina a proposta; o condutor original confere e confirma com sua assinatura. O registro anterior permanece preservado para consulta. A aplicação só atualiza a versão vigente depois de validar as duas partes e a revisão da ocorrência.

### Requisitos funcionais e não funcionais

Os requisitos funcionais descrevem o que o sistema oferece aos usuários. Entre eles estão o cadastro público de condutores, a aprovação administrativa, o login, a sessão autenticada, a gestão de veículos, setores e usuários, o registro em etapas das viagens, a assinatura, o cálculo da distância, a consulta histórica, o dashboard, a geração de documentos e o fluxo de correções.

Os requisitos não funcionais definem as qualidades necessárias para que as funcionalidades sejam confiáveis e utilizáveis. A interface deve adaptar-se a diferentes tamanhos de tela. A API deve validar entradas e permissões, sem confiar apenas nas verificações feitas pelo navegador. As operações que dependem umas das outras devem preservar consistência no banco. O sistema também precisa tratar erros de modo compreensível e manter configurações sensíveis fora do repositório.

### Regras de negócio e organização das etapas

O cadastro público cria apenas uma conta de condutor pendente, que não acessa as funções protegidas até ser aprovada. O usuário não escolhe um perfil privilegiado durante o cadastro. O condutor autenticado fica associado à sua própria identidade, evitando que informe outra pessoa como responsável pela viagem.

A quilometragem final não pode ser inferior à inicial, a chegada não pode anteceder a saída e a distância não é digitada manualmente. A ocorrência só passa a concluída quando recebe assinatura válida do próprio condutor. Uma viagem pode iniciar em um dia e terminar no seguinte. O mesmo veículo ou condutor não pode possuir duas viagens em andamento; é necessário concluir e assinar a anterior antes de iniciar outra.

O desenvolvimento foi organizado em etapas incrementais. Primeiro foram definidos o problema, os usuários e a estrutura inicial. Depois foram modelados o banco e a autenticação. Na etapa de integração, os cadastros administrativos e o CRUD de veículos passaram a conectar interface, API e MySQL. Em seguida foram implementados o fluxo das ocorrências, a finalização, o histórico e os documentos. Por fim, foram acrescentados dashboard, exportação, gestão de usuários, correções e testes. O projeto permaneceu no mesmo repositório durante sua evolução.

> **Imagem sugerida:** capturar o menu lateral do sistema depois do login. Se possível, comparar as opções de condutor e administrador. Oculte os dados da conta utilizada.

## 3. Tecnologias utilizadas

A interface utiliza HTML, CSS e JavaScript. HTML define a estrutura das páginas, títulos, formulários, tabelas e regiões de conteúdo. CSS define cores, espaçamentos, dimensões, hierarquia visual e adaptação para celular. JavaScript responde às ações dos usuários, valida informações para orientar o preenchimento e atualiza elementos do DOM sem reconstruir manualmente toda a página.

A comunicação entre navegador e servidor é feita com a Fetch API. Quando o usuário envia um formulário, o JavaScript prepara os dados e faz uma requisição HTTP para a API. O navegador não se conecta diretamente ao MySQL. Essa separação permite que o servidor aplique as regras de negócio e mantenha as credenciais do banco fora do código público da interface.

No servidor, Node.js executa JavaScript fora do navegador e Express organiza as rotas, middlewares e respostas HTTP. A divisão por pastas separa responsabilidades. As rotas identificam os caminhos e métodos aceitos. Controllers recebem requisições e organizam respostas. Services executam as regras de negócio e consultam ou alteram dados. Utilitários concentram validações compartilhadas. A camada de banco administra as conexões.

MySQL é o banco relacional do sistema, e MySQL Workbench é utilizado para administrar o schema e inspecionar tabelas e relações. A biblioteca mysql2 conecta o Node.js ao banco. O pacote jsonwebtoken implementa os tokens JWT. O algoritmo scrypt, disponível no ecossistema Node.js, é utilizado para derivar hashes de senha com salt individual. Temporal ajuda a tratar data, hora e fuso local. PDFKit produz documentos PDF, ExcelJS cria planilhas e pngjs valida imagens PNG usadas como assinatura.

As dependências estão declaradas nos arquivos package.json e package-lock.json do backend. As variáveis locais, incluindo usuário e senha do MySQL e segredo JWT, ficam no arquivo backend/.env, ignorado pelo Git. O arquivo backend/.env.example serve como modelo e não contém as credenciais reais.

> **Imagem sugerida:** mostrar no VS Code a árvore de pastas do projeto, com backend, frontend, sql e docs visíveis.

## 4. Banco de dados

### Modelagem e estrutura

O banco foi modelado para representar os dados do fluxo e as relações entre eles. A tabela usuarios armazena identificação, credenciais protegidas, perfil e situação da conta. A tabela veiculos contém os dados dos veículos, seu estado de uso e informações de arquivamento. A tabela setores reúne os setores selecionáveis no registro de viagem. A tabela ocorrencias concentra as informações de cada deslocamento, incluindo referências ao condutor, veículo e setor, os horários, as quilometragens e a assinatura vigente.

A tabela passageiros permite associar nomes opcionais a uma ocorrência sem obrigar essas pessoas a terem contas no sistema. A tabela correcoes_ocorrencia mantém as propostas de correção, a justificativa, a revisão usada como base, os participantes, o conteúdo anterior, o conteúdo proposto e as duas assinaturas. A tabela auditoria registra operações relevantes e permite identificar quem realizou uma ação e quando ela aconteceu.

### Chaves e relacionamentos

As chaves primárias identificam cada linha de forma única. As chaves estrangeiras conectam os registros relacionados e impedem que uma ocorrência aponte para um condutor, veículo ou setor inexistente. Uma ocorrência pode ter vários passageiros e mais de uma correção ao longo do histórico. Usuários também aparecem relacionados a ações de aprovação, criação, assinatura ou auditoria.

Essa estrutura reduz duplicação e mantém as relações entre os dados. Por exemplo, a ocorrência guarda a referência do veículo em vez de repetir todos os dados do veículo no próprio registro. No momento da consulta, o sistema combina essas relações para exibir placa, modelo, condutor e setor. Quando um veículo é arquivado, a referência histórica continua existindo e as viagens anteriores ainda podem ser consultadas.

### Restrições, integridade e SQL

As restrições CHECK validam condições importantes, como quilometragem não negativa, km final não inferior ao inicial e presença de assinatura para uma ocorrência concluída. Índices únicos auxiliam a impedir que o mesmo condutor ou veículo tenha mais de uma ocorrência em andamento, inclusive quando duas solicitações chegam quase ao mesmo tempo.

Os horários são armazenados em UTC com a data completa e convertidos para apresentação no fuso America/Sao_Paulo. A distância é gerada com base nos quilômetros informados. A aplicação utiliza consultas parametrizadas: valores fornecidos pelo usuário são passados como parâmetros em vez de concatenados ao texto SQL. Isso reduz o risco de que uma entrada altere a estrutura da consulta.

A aplicação utiliza SELECT para consultar, INSERT para criar e UPDATE para alterar registros. DELETE aparece em operações controladas, como substituir passageiros durante uma correção, dentro de uma transação. Para veículos, o endpoint DELETE realiza arquivamento lógico por meio de atualização, preservando o histórico. O arquivo sql/banco.sql reúne a criação inicial do schema, as tabelas, as relações, restrições e dados fictícios básicos. Ele não deve ser executado novamente sem verificar uma instalação já existente.

> **Imagem sugerida:** no MySQL Workbench, use Database → Reverse Engineer para gerar ou abrir o diagrama ER. Enquadre as sete tabelas e as relações com texto legível.

## 5. Desenvolvimento do back-end

### Servidor e organização da API

O arquivo backend/server.js é o ponto de inicialização do servidor. Ele carrega as configurações locais, valida o segredo usado nos tokens e começa a escutar na porta configurada. O arquivo backend/app.js monta a aplicação Express, registra middlewares, associa as rotas da API e disponibiliza os arquivos estáticos do front-end.

A conexão com MySQL fica numa camada própria e usa um pool de conexões. O pool permite reutilizar conexões e evita que cada requisição crie uma conexão isolada sem controle. A sessão MySQL é configurada em UTC para manter coerência com a conversão de datas. As rotas são separadas por domínio: autenticação, cadastros, ocorrências, dashboard e usuários.

Os controllers são responsáveis pela comunicação HTTP: recebem parâmetros e corpo da requisição, chamam serviços e devolvem respostas. Os services concentram as regras de negócio e a persistência. Essa divisão facilita localizar uma alteração. Por exemplo, uma mudança na validação de quilometragem pertence ao serviço ou utilitário de validação correspondente; a resposta HTTP fica no controller.

### CRUD de veículos e operações

O CRUD administrativo de veículos contempla criação, consulta, alteração e exclusão lógica. POST /api/veiculos cria um registro. GET /api/veiculos lista os veículos autorizados, enquanto GET /api/veiculos/:id busca um específico. PUT /api/veiculos/:id altera os dados. DELETE /api/veiculos/:id arquiva.

Todas essas operações exigem administrador ativo na API. A autorização não depende de o botão estar visível na tela. O arquivamento retira o veículo das opções atuais, mas preserva seu registro e as ocorrências ligadas a ele. Essa escolha evita apagar o contexto de uma viagem antiga quando o veículo deixa de ser usado.

A validação do servidor verifica campos obrigatórios, formato de placa, identificadores, duplicidade e estado de veículos e setores. Se uma entrada for inválida, a API retorna erro sem persistir dados. Operações administrativas geram auditoria para que mudanças relevantes possam ser rastreadas.

### Fluxo de ocorrência e tratamento de erros

No início da viagem, a API obtém o condutor da sessão, valida o veículo e o setor, confirma que estão ativos e verifica se já existe ocorrência em andamento para o condutor ou veículo. A ocorrência, passageiros opcionais e auditoria são gravados de maneira consistente. Na chegada, a API valida horário e quilometragem e registra os dados. A viagem permanece aberta até a assinatura válida do condutor.

As transações protegem operações compostas. Se parte de uma ação falhar, o conjunto pode ser revertido em vez de deixar o banco num estado incompleto. O middleware de erros converte situações conhecidas em respostas HTTP adequadas, como não autenticado, proibido, inválido, conflito ou registro não encontrado. Erros inesperados não devem revelar SQL, credenciais nem detalhes internos da aplicação.

> **Imagem sugerida:** entre como administrador, abra Veículos e capture a lista e o formulário de edição. Opcionalmente, mostre na aba Rede/Network uma chamada POST, GET, PUT ou DELETE.

## 6. Autenticação e segurança

O cadastro público cria uma conta de condutor pendente. Ela precisa ser aprovada pelo administrador antes de usar as funções protegidas. O cadastro não aceita que o usuário escolha ser administrador ou defina a própria situação como ativa. O primeiro administrador é criado por procedimento local no terminal, e não por uma rota pública.

No login, o servidor procura a conta e compara a senha informada com o hash armazenado. O projeto utiliza scrypt com salt individual; a senha original não é armazenada em texto puro. Depois da autenticação, o servidor emite JWT em cookie HttpOnly com validade limitada. Essa configuração reduz a possibilidade de scripts no navegador lerem diretamente o token. O logout encerra a sessão removendo o cookie.

O segredo usado para assinar tokens e as credenciais do banco ficam em backend/.env, fora do controle de versão. O arquivo não deve ser publicado no GitHub nem mostrado em capturas. Em cada requisição protegida, o middleware valida o token e consulta o estado atual da conta no banco. Isso permite bloquear o acesso de uma conta inativada mesmo se ela ainda tiver uma sessão anteriormente emitida.

A API aplica permissões conforme o perfil. O condutor consulta apenas as próprias ocorrências e registra saída, chegada e assinatura para si. O perfil Consulta pode pesquisar e visualizar sem alterar. O administrador aprova contas, gerencia cadastros e propõe correções. A proteção acontece no servidor e não depende apenas da interface ocultar botões.

Outras medidas incluem limite de tentativas em rotas de autenticação, limite do tamanho do JSON, validação de campos, proteção de origem nas operações de escrita, consultas parametrizadas e cabeçalhos de segurança. A assinatura desenhada é uma confirmação dentro do protótipo; não constitui assinatura digital certificada.

> **Imagem sugerida:** mostre a tela de Aprovações ou Usuários no perfil administrador. Oculte nomes, e-mails e matrículas.

## 7. Desenvolvimento do front-end

As páginas do front-end são estruturadas em HTML e estilizadas com CSS. A identidade escolhida usa tons de grafite, texto claro e detalhes verdes. O menu lateral agrupa as opções conforme o perfil e se adapta a telas pequenas. A organização visual busca tornar mais claras as ações disponíveis, pois a navegação deve permitir que o usuário encontre cadastro, viagem, histórico e administração.

O JavaScript do front-end está dividido em módulos ligados às funcionalidades. Os scripts escutam eventos de formulários e botões, coletam dados, apresentam mensagens e chamam a função de API baseada em Fetch. Quando a resposta chega, o código atualiza o DOM, como a lista de veículos, cartões do dashboard ou detalhes da ocorrência.

Na tela de início de viagem, o usuário seleciona veículo e setor disponíveis, informa horário, quilometragem inicial e itinerário. Passageiros podem ser acrescentados, mas são opcionais. No encerramento, o condutor informa chegada e km final e desenha a assinatura numa área canvas que funciona com mouse ou toque. A interface pode alertar sobre campos incompletos, mas o servidor valida novamente as regras antes de gravar.

O dashboard mostra indicadores e viagens recentes. O histórico apresenta busca, filtros e paginação. Os detalhes permitem visualizar dados e abrir PDF ou impressão. A exportação Excel é disponibilizada para o perfil autorizado. A interface também apresenta estados de carregamento, erros, mensagens de sucesso e listas vazias.

> **Imagem sugerida:** para o dashboard, entre no sistema e abra Início; capture os indicadores e viagens recentes. Para histórico, abra Todas as viagens e mostre a área de pesquisa/filtros. Para o formulário, abra Nova viagem. Use dados fictícios e oculte informações pessoais.

## 8. Integração do sistema

A integração começa no navegador. O usuário preenche um formulário e o JavaScript coleta os dados. A Fetch API envia uma requisição à rota Express. Antes de chegar à regra de negócio, middlewares verificam a origem, a autenticação e a autorização. O controller trata o formato HTTP e aciona o service. O service valida dados e regras, executa SQL parametrizado no MySQL e devolve o resultado. A resposta volta ao front-end, que atualiza o DOM ou inicia o download de um documento.

Quando uma viagem começa, o servidor identifica o condutor usando a sessão autenticada. Ele não aceita um condutor arbitrário enviado pelo formulário. Valida veículo e setor, verifica conflito por viagem em andamento e grava a ocorrência e passageiros, quando houver. O MySQL gera identificador e distância. Quando a chegada é registrada, o status ainda fica em andamento; somente a assinatura do condutor conclui e libera o veículo e a pessoa.

Na consulta histórica, a API aplica filtros de acordo com o perfil. O condutor não recebe informações de viagens de outros condutores, enquanto os perfis autorizados consultam a frota. PDF, impressão e Excel são produzidos com dados persistidos, de modo que os documentos não dependem de nova digitação.

A correção demonstra integração entre interface, API e banco em uma regra mais complexa. O administrador envia uma proposta com justificativa e assinatura. A versão vigente permanece sem mudanças enquanto o condutor original analisa. Na confirmação, o servidor verifica identidade, revisão e conteúdo assinado. A transação atualiza os dados, passageiros e assinatura, preserva snapshot anterior e registra auditoria. Se a confirmação não for válida, as mudanças não são aplicadas.

> **Imagem sugerida:** abra uma ocorrência concluída pelo histórico e capture a tela de detalhes. Opcionalmente, mostre o PDF gerado para a mesma ocorrência.

## 9. Testes e validação

Os testes do projeto verificam funções isoladas, a integração com MySQL e a interação pelo navegador. Testes unitários abrangem validações de entradas, autenticação, datas, filtros, conteúdo de PDF, impressão e planilhas. Testes de integração usam uma instância MySQL temporária separada do banco de desenvolvimento. Testes de interface percorrem fluxos com Chrome.

Os cenários de autenticação incluem cadastro pendente, aprovação, senha incorreta, token inválido, conta inativa e operação proibida. Os cadastros verificam criação, consulta, edição, duplicidade, validações, auditoria e arquivamento sem perder ocorrências associadas. Os fluxos de viagem testam quilometragem inválida, chegada no dia seguinte, assinatura, conclusão e tentativas simultâneas usando o mesmo condutor ou veículo.

Também são testados histórico e filtros, privacidade entre perfis, geração de PDF e Excel, gestão de usuários, proteção do último administrador ativo e correções com assinaturas. A interface foi avaliada em larguras de celular e computador. Os testes de integração isolados são planejados para evitar inserir dados de teste no banco local.

Resultados registrados anteriormente no plano do projeto: 29 testes unitários aprovados, um teste integrado ignorado pela suíte unitária porque é executado separadamente, e 46 testes de integração/interface aprovados. Esses números são históricos; execute os comandos novamente antes da entrega e informe os resultados que aparecerem na execução atual. Na raiz do projeto, npm test executa testes unitários; npm run test:integracao executa integração com MySQL temporário; npm run test:interface também usa o navegador.

> **Imagem sugerida:** execute os testes antes de capturar a tela do terminal. Mostre o resumo de aprovação e evite expor variáveis privadas ou credenciais.

## 10. Análise crítica e possibilidades de melhoria

Um desafio foi transformar um processo em papel em um fluxo digital sem perder as etapas e regras importantes. A separação de saída, chegada e assinatura evita concluir a viagem antes da confirmação do condutor. Também foi necessário validar dados no servidor, pois uma interface pode ser contornada por requisições diretas à API.

O tratamento de datas precisou considerar viagens que atravessam a meia-noite. O sistema trabalha com data e hora completas, armazena em UTC e apresenta no horário local. A distância derivada dos quilômetros evita que o navegador determine um valor livremente. Restrições no banco e transações ajudam a manter dados coerentes quando várias solicitações acontecem ao mesmo tempo.

As permissões também exigiram atenção. A API consulta a situação e o perfil atuais no banco e limita a consulta do condutor às próprias viagens. O arquivamento lógico foi escolhido para preservar vínculos históricos. A correção de ocorrência utiliza snapshot e assinaturas, porque uma alteração administrativa não deve apagar silenciosamente o registro anterior.

Uma limitação conhecida é que uma proposta assinada pelo administrador não pode ser editada, cancelada ou rejeitada pelo sistema; permanece pendente até o condutor responder. Por isso, os dados e a justificativa devem ser conferidos antes do envio. A assinatura desenhada é um recurso de protótipo, sem certificação digital. O sistema não inclui GPS, mapas, manutenção, combustível ou integração com ERP, pois essas funções não fazem parte do escopo definido.

Como melhorias futuras, poderiam ser estudados mecanismos auditados de cancelamento ou rejeição de proposta, recuperação de acesso, rotinas de backup, monitoramento e implantação segura em hospedagem. Essas mudanças exigiriam novos requisitos, revisão de segurança e testes. O projeto proporcionou prática com modelagem de banco, SQL, APIs, autenticação, DOM, Fetch, transações e validação.

> **Imagem sugerida:** se houver correção aplicada com dados fictícios, capture a comparação de versões no detalhe. Não crie uma alteração real apenas para obter uma imagem.

## 11. Conclusão

O Sistema de Controle de Frotas foi desenvolvido para centralizar as informações de viagens que antes eram anotadas em papel e redigitadas em planilha. A integração entre interface web, API Express e MySQL permite registrar uma vez, consultar histórico e gerar documentos a partir das informações persistidas.

No escopo do MVP foram implementados autenticação, perfis, gestão administrativa, CRUD de veículos, registro e conclusão de viagens, cálculo de distância, assinatura, dashboard, histórico, filtros, PDF, impressão, Excel e correções auditadas. As regras são verificadas no back-end e apoiadas pelas relações e restrições do banco.

O desenvolvimento exigiu compreender o processo, modelar dados, organizar rotas e serviços, construir telas, conectar as camadas e validar operações positivas e negativas. A experiência consolidou conhecimentos de programação web, banco relacional, segurança, persistência e testes. Como protótipo acadêmico, o sistema mantém limites que precisam ser explicados. Na apresentação, devem ser usados dados fictícios e o estudante precisa conseguir explicar as decisões e os fluxos implementados.

## 12. Referências

EXPRESS. **Express documentation**. Disponível em: https://expressjs.com/. Acesso em: [PREENCHER DATA].

MDN WEB DOCS. **Fetch API**. Disponível em: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API. Acesso em: [PREENCHER DATA].

MYSQL. **MySQL 8.0 Reference Manual**. Disponível em: https://dev.mysql.com/doc/refman/8.0/en/. Acesso em: [PREENCHER DATA].

NODE.JS. **Node.js documentation**. Disponível em: https://nodejs.org/docs/. Acesso em: [PREENCHER DATA].

PDFKIT. **PDFKit documentation**. Disponível em: https://pdfkit.org/. Acesso em: [PREENCHER DATA].

PROJETO WEB FINAL. **Atividade de Retomada — Projeto Web Final**. Orientações fornecidas pelo professor, 2026.

SISTEMA DE CONTROLE DE FROTAS. **Código-fonte, script SQL e documentação do projeto**. Repositório GitHub: [INSERIR LINK]. Acesso em: [PREENCHER DATA].

## Formatação para a entrega

O professor exige pelo menos dez páginas de conteúdo, sem contar capa, sumário, referências e anexos. Ao transferir este texto para o editor, use papel A4, Arial ou Times New Roman tamanho 12, espaçamento entre linhas 1,5, alinhamento justificado, margens superior e esquerda de 3 cm e inferior e direita de 2 cm. A numeração deve começar na introdução. O arquivo final precisa ser exportado em PDF e enviado pelo Microsoft Teams junto com o link do repositório GitHub.


# Arquitetura de Software — Modelagem Visual de Componentes

**Sistema escolhido:** Spotify
**Escopo modelado:** fluxo de **buscar e tocar uma música**

Entregável da Semana 01 — diagrama de componentes UML (100% modelagem visual, sem código).

## Diagrama

![Diagrama de Componentes UML — Spotify](diagrama/diagrama-componentes-spotify.svg)

Arquivos na pasta [`diagrama/`](diagrama/):

| Arquivo | Para quê |
|---|---|
| `diagrama-componentes-spotify.pdf` | versão exportada para leitura/impressão |
| `diagrama-componentes-spotify.svg` | versão exportada em vetor (abre no navegador) |
| `diagrama-componentes-spotify.drawio` | arquivo-fonte editável (abrir em [draw.io](https://app.diagrams.net)) |

---

## Parte 1 — Definição do Escopo e Componentes

### Escopo

O Spotify inteiro é grande demais para um único diagrama de alto nível. Recortamos apenas o
**caminho que uma música percorre até tocar**: o usuário faz login, busca por uma faixa, abre
uma playlist e aperta play.

**Está dentro do escopo:** autenticação, busca no catálogo, playlists, autorização da
reprodução e entrega do arquivo de áudio.

**Está fora do escopo:** recomendação e algoritmo de descoberta ("Discover Weekly"),
pagamentos e assinatura, podcasts, Spotify Connect (tocar em outro dispositivo), rádio social
e painel de artistas. Esses blocos existem no sistema real, mas não participam do fluxo de
tocar uma música e só poluiriam a visão de alto nível.

### Componentes e responsabilidades

| # | Componente | Tipo | Responsabilidade |
|---|---|---|---|
| 1 | **App Cliente** | cliente | Interface com o usuário (mobile, desktop e web). Monta as telas, guarda o token da sessão, pede os dados à API e consome o fluxo de áudio. Não contém regra de negócio. |
| 2 | **Load Balancer** | infraestrutura | Recebe todo o tráfego de entrada e distribui entre as réplicas do API Gateway. Faz health check e tira de rotação a réplica que parar de responder. |
| 3 | **API Gateway** | borda | Porta única de entrada da API. Valida o token em toda requisição, aplica *rate limit* e roteia cada chamada para o serviço dono daquele assunto. Esconde do cliente a divisão interna em serviços. |
| 4 | **Serviço de Autenticação** | domínio | Valida e-mail e senha, emite e renova o token de acesso e encerra a sessão. É o único componente que lê a tabela de credenciais. |
| 5 | **Serviço de Catálogo e Busca** | domínio | Responde às buscas e devolve os metadados de músicas, artistas e álbuns (título, duração, capa, ID da faixa). Não entrega áudio — entrega informação sobre o áudio. |
| 6 | **Serviço de Playlists** | domínio | Cria, lê e altera playlists e a biblioteca do usuário (curtidas, "Músicas Curtidas", ordem das faixas). |
| 7 | **Serviço de Streaming** | domínio | Verifica se aquele usuário pode tocar aquela faixa (região, tipo de plano) e devolve uma **URL assinada e temporária** do arquivo de áudio. Ele autoriza a reprodução; não transporta os bytes. |
| 8 | **Cache (Redis)** | infraestrutura | Guarda em memória os resultados de busca e os metadados mais pedidos, com tempo de expiração. Evita que a mesma consulta bata no banco milhares de vezes por segundo. |
| 9 | **BD Usuários** | dados | Armazena contas, credenciais e sessões. |
| 10 | **BD Catálogo** | dados | Armazena o catálogo: músicas, artistas, álbuns e o caminho do arquivo de áudio correspondente. |
| 11 | **BD Playlists** | dados | Armazena as playlists e a biblioteca de cada usuário. |
| 12 | **Armazenamento de Áudio** | dados | *Object storage* com os arquivos de áudio propriamente ditos, em várias qualidades de codificação. |
| 13 | **CDN de Áudio** | infraestrutura | Rede de distribuição que entrega os blocos (*chunks*) de áudio a partir do servidor de borda mais próximo do usuário. Busca o arquivo no Armazenamento de Áudio na primeira vez e o mantém em cache. |
| 14 | **Réplica de Leitura** | dados | Cópia do BD Catálogo mantida por replicação assíncrona, usada para distribuir a carga de leitura e assumir o lugar do primário em caso de falha. |

> **Por que um banco por serviço?** Cada serviço é dono do seu próprio banco e ninguém lê o
> banco do vizinho — quem precisa de um dado pede pela interface do serviço dono dele. Isso
> mantém a separação de responsabilidades de verdade: dá para trocar o banco das playlists
> sem quebrar a busca.

---

## Parte 2 — O Diagrama UML

O diagrama está na pasta `diagrama/` nos três formatos citados acima.

Convenções usadas:

- Cada componente é um retângulo com o **ícone UML de componente** no canto superior direito e
  o estereótipo `«component»` (ou `«database»`, para dados).
- As ligações são **setas tracejadas de dependência**, que apontam **de quem chama para quem é
  chamado**, e levam o nome da interface consumida (`IBusca`, `ICache`, `IStreaming`…) ou o
  protocolo (`REST/HTTPS`, `SQL`).
- As cores separam os papéis: **âmbar** = infraestrutura/escala, **verde** = borda,
  **azul** = serviço de domínio, **roxo** = dado/armazenamento, **vermelho** = ponto único de
  falha. A legenda está no rodapé do próprio diagrama.

---

## Parte 3 — Desafio

### Componentes de infraestrutura e escala adicionados

Três componentes do diagrama não fazem parte da regra de negócio: existem só para o sistema
aguentar carga.

- **Load Balancer**, na frente do API Gateway, para que o gateway possa rodar em várias
  réplicas e nenhuma delas seja um gargalo.
- **Cache (Redis)**, ao lado dos serviços de Catálogo e Playlists, porque busca é uma operação
  de leitura repetitiva: a mesma consulta por um artista popular pode ser respondida da memória
  em vez de ir ao banco.
- **CDN de Áudio**, entre o App Cliente e o Armazenamento de Áudio, porque áudio é pesado e
  precisa chegar com baixa latência. Sem CDN, todo mundo no mundo baixaria do mesmo lugar.

### Narrativa do fluxo: o usuário aperta "Play"

O usuário abre o app e busca por uma música. O **App Cliente** envia uma requisição HTTPS para
o **Load Balancer**, que escolhe uma das réplicas do **API Gateway**. O gateway valida o token
da sessão (emitido antes pelo **Serviço de Autenticação**) e roteia a busca para o **Serviço de
Catálogo e Busca**. Esse serviço consulta primeiro o **Cache (Redis)**; se o termo já tiver sido
buscado há pouco, a resposta volta da memória. Caso contrário, ele lê o **BD Catálogo**, grava o
resultado no cache e devolve a lista de faixas, que o app exibe na tela.

O usuário então toca em uma faixa da sua playlist. O App Cliente chama de novo o API Gateway,
que dessa vez roteia para o **Serviço de Streaming**. Esse serviço confere se o usuário tem
direito de tocar aquela faixa naquela região e, estando tudo certo, consulta o **Armazenamento
de Áudio** e devolve ao app uma **URL assinada com validade curta** — e não o arquivo em si.

De posse da URL, o **App Cliente** passa a baixar os blocos de áudio diretamente da **CDN de
Áudio**, que entrega do servidor de borda mais próximo. Se for a primeira vez que aquela faixa
é pedida naquela região, a CDN busca o arquivo no Armazenamento de Áudio e o guarda para os
próximos ouvintes. A música começa a tocar enquanto os blocos seguintes ainda estão sendo
baixados — por isso ela começa quase instantaneamente.

### Bônus — ponto único de falha (SPOF) e solução

O **BD Catálogo** está marcado em vermelho no diagrama porque é um ponto único de falha: ele é
o único componente que guarda os metadados de todas as músicas. Se ele cair, o Serviço de
Catálogo e Busca para, e sem metadados o app não consegue nem listar as faixas nem descobrir
qual arquivo pedir — ou seja, **ninguém consegue achar música para tocar**, mesmo com todos os
outros serviços de pé. O cache disfarça o problema por alguns minutos, até os registros
expirarem, e depois a busca quebra inteira.

**Solução proposta no diagrama:** replicar o banco. Uma **Réplica de Leitura** recebe os dados
do primário por replicação assíncrona e fica pronta para dois papéis: absorver parte da carga
de leitura em operação normal e ser **promovida a primário automaticamente** (*failover*) se o
primário parar de responder. O mesmo raciocínio vale para os outros bancos; destacamos o do
catálogo por ser o mais crítico neste fluxo.

---

## Parte 4 — Reflexão

### Qual a importância de desenhar a arquitetura antes de começar a codificar?

Arquitetura é a **planta de uma casa**. Ninguém levanta parede para depois descobrir onde vai
passar o encanamento — e em software o custo de descobrir tarde é o mesmo: retrabalho.

Desenhar primeiro força três coisas a acontecerem antes do primeiro commit:

1. **Decidir as fronteiras.** Ao desenhar, somos obrigados a responder "de quem é essa
   responsabilidade?". Foi desenhando que ficou claro que o Serviço de Streaming autoriza a
   reprodução mas não transporta o áudio — quem transporta é a CDN. Essa separação, descoberta
   no papel, teria custado uma refatoração inteira se descoberta no código.
2. **Enxergar os gargalos antes de existirem.** O desenho mostra onde as setas convergem. É
   olhando para o diagrama que se percebe que todas as buscas caem no mesmo banco, e é aí que
   entram o cache e a réplica — decisões de escala tomadas antes do sistema cair, e não durante
   a madrugada em que ele cai.
3. **Evitar retrabalho.** Mudar uma caixa no draw.io custa trinta segundos. Mudar o mesmo
   acoplamento depois de dez mil linhas escritas custa semanas.

### Como o diagrama ajuda na comunicação entre a equipe técnica e os stakeholders?

O diagrama de componentes funciona porque é **o mesmo documento lido em dois níveis**.

**Para a equipe técnica**, ele é um contrato. Cada seta é uma interface combinada, então o time
de playlists sabe exatamente o que pode pedir ao time de catálogo — e dá para dividir o
trabalho entre pessoas sem que elas precisem combinar tudo a cada passo. Também é ele que
orienta quem acabou de entrar no projeto: entender o sistema vira uma conversa de dez minutos
em vez de duas semanas lendo código.

**Para os stakeholders** (investidores, gerentes, product managers), ele traduz decisão técnica
em consequência de negócio, sem exigir que ninguém leia código. Os blocos mostram em que áreas
o dinheiro está sendo investido; a caixa vermelha do SPOF mostra, em uma imagem, por que vale a
pena pagar por um banco replicado — "se esta caixa cair, ninguém ouve música hoje" é um
argumento que qualquer pessoa entende, e muito mais convincente do que uma explicação sobre
replicação assíncrona.

No fim, o maior valor do diagrama é **alinhar o entendimento de todo mundo em uma figura só**.
Quando a conversa acontece em cima do desenho, as divergências aparecem ali — apontando para
uma seta — em vez de aparecerem na integração, quando já é caro consertar.

---

## Ferramenta

Diagrama feito em [draw.io](https://app.diagrams.net) (biblioteca UML). O arquivo-fonte
`.drawio` está versionado junto com as exportações, para que o diagrama possa ser editado
depois sem precisar refazê-lo.

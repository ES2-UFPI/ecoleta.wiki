# Camada de Visualização
![Camada de visualização](https://user-images.githubusercontent.com/23065588/158285726-e1e037ba-6050-4f0b-af51-d864bae629bb.png)
* Essa camada é responsável por apresentar visualmente os dados brutos do sistema de forma amigável ao cliente. Essa camada possui três módulos:
1. Navegação, subdividido em: Descarte de itens e busca por pontos. Essas funções possuem suas particularidades específicas dentro do sistema e por isso foram subdivididas. Cada partição pode haver mais de uma página. A parte de descarte de item faz referência a função de descarte de lixo descartável, que possuirá uma composição de algumas telas. Já a parte de busca de pontos refere-se a busca de pontos de descarte, que também possuirá algumas páginas.
2. Conta, subdividido em: cadastros de empresa, gestor e controle de perfil. A parte de cadastros são responsáveis pelo controle de usuários específicos dentro do sistema. Já o perfil controla a exibição de dados de conta do usuário.
3. Gestão, subdividido em: gestão de região, ponto e item. Essas funções fazem parte do controle que o gestor terá para dispor dados necessários para que usuários do tipo cliente consigam descartar lixos em pontos específicos da cidade, especificados pelos tipos de lixo que cada local aceita. Aqui teremos telas para o CRUD do sistema.

# Camada de Negócio
![Camada de negócio](https://user-images.githubusercontent.com/23065588/158285734-bdd68a64-df6e-4943-98a8-e0333e9d6e0c.png)
* Essa camada é responsável por aplicar lógica e regras de negócio no sistema. Cada módulo é responsável por uma lógica específica no sistema. A junção de todos eles faz o sistema possuir a lógica desejada para a execução dos processos projetados. Essa camada faz o meio campo, interagindo com as outras duas camadas, onde ela organiza os dados e repassa os mesmos de uma camada a outra.

# Camada de Dados
* Essa camada é responsável por persistir os dados em um banco e gerenciá-los. Sua estrutura se assemelha a camada de negócio, onde possui relacionamentos diretos e/ou indiretos com cada entidade do sistema.

# Padrões de Projeto
Na camada de Visualização será utilizado o padrão de projeto comportamental **State**, que altera o comportamento da interface a partir das mudanças entre camadas ou entre usuários da aplicação. Esse padrão é nativo no framework React. Na camada de Negócio será utilizado o **Facade**, que forcenerá uma interface unificada para um conjunto de interfaces em um subsistema. Esse padrão é nativo no framework Laravel.

# Detalhes da implementação
## Diagrama da Camada de Visualização
A camada de visualização possui três partes, que são: 
1. Cliente;
2. Empresa; 
3. Gestor.

Essa separação foi planejada para apresentar as principais telas que cada usuário no sistema poderá interagir. Todas são implementadas por componentes do framework React. Alguns dos componentes serão comuns a todos os usuários, por isso não serão necessariamente atribuidos a uma determinada parte da camada.

Obs: as setas usadas servem para apontar que um componente possui o outro, pois a montagem dos componentes será feita de uma forma que um componente seja o pai de outros componentes, fazendo então a composição completa das telas.

### Cliente
![visualizacao do cliente](https://user-images.githubusercontent.com/23065588/158703635-2c906449-42cc-4145-a4a0-0d3c3432713b.png)

Essa parte do cliente apresenta os principais componentes do cliente, que são Home, Profile, SearchBar e SearchBarResult. SearchBar e Profile estão contidas em Home, pois para chegar nessas telas é necessário o intermédio da Home. Já a SearchBarResult só é acessada após o uso da SearchBar, ou seja, depois de realizar uma busca.

### Empresa
![visualizacao da empresa](https://user-images.githubusercontent.com/23065588/158703766-771306a5-d13d-4a2e-93e0-115e7d4156cf.png)

Essa camada da empresa apresenta seus principais componentes, que são Home, Profile, DisposalBag e Rescue. Qualquer componente necessida da Home para ser acessada.

### Gestor
![visualizacao do gestor](https://user-images.githubusercontent.com/23065588/158704292-2d194b91-d153-47d1-a8c8-f4ca1fff0589.png)

Essa parte do gestor apresenta seus principais componentes, que são Home, Profile, DisposalBag, DisposalBagList, Region, Point, Item e suas Lists. Vemos novamente que Home contém todos os componentes principais, como Profile, DisposalBag, Region, Point e Item. Já eles possuem componentes filhos específicos que só podem ser acessados através deles, que são DisposalBagList e as Lists de Region, Point e Item.

## Diagrama da Camada de Negócio
![](https://user-images.githubusercontent.com/23065588/158378751-eaa16fb7-ecaf-49fe-9177-f691a0c12d93.png)

Essa camada é composta de 8 unidades básicas: User, State, City, Region, Point, Item, Disposal Bag e Rescue. Cada uma delas implementa todas as funções associadas aos casos de uso que as próprias apresentam. Um exemplo, a unidade User fornece uma função chamada addUser, que por sua vez é usada em uma página para criação de um novo usuário no sistema. Esse novo usuário por consequência é salvo no banco de dados. Observe que essas unidades são objetos na aplicação, que são todas implementadas por intermédio de orientação a objetos na API.

## Diagrama da Camada de Dados
![](https://user-images.githubusercontent.com/23065588/158378652-6fa9171e-525b-45c2-99bb-7737cb624c0a.png)

A camada de Dados é implementada em um SGBD e usada em conjunto com as classes da camada de negócio. Essa camada é responsável por toda comunicação entre o banco de dados e a camada de negócio.
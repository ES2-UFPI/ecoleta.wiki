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
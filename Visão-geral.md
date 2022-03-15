# Visão Geral

![Projeto Arquitetural em Camadas](https://user-images.githubusercontent.com/23065588/158282548-941b19e3-ca51-4a22-bbf5-a4a2035c2d0f.png)

<p>O Ecoleta possui um padrão arquitetural do tipo em camadas, que são a: Visualização, Negócio e Dados.</p>
<p>A camada de visualização é responsável por apresentar telas ao cliente, onde o mesmo interagirá diretamente. Essa camada quem irá apresentar os dados brutos da aplicação, mas de forma amigável.</p>
<p>A camada de negócio é responsável por realizar o intermédio entre a camada de visualização e de dados, aplicando lógicas e regras específicas para cada função implementada no sistema.</p>
<p>E por fim, a camada de dados é responsável por realizar o armazenamento e gestão dos dados manipulados no sistema. É essa camada que interage diretamente com o banco de dados. É somente ela que pode realizar um CRUD (create, read, update and delete) nos dados do banco.</p>
<p>Observe o fluxo que o desenho acima mostra. As camadas devem obedecer uma sequência especifica de comunicação para manter a coerência e organização dos dados em cada camada.</p>
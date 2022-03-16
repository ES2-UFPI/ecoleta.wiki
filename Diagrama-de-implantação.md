# Diagrama de implantação
Abaixo é apresentado o Diagrama de Implantação do Ecoleta:
![diagrama de implantação](https://user-images.githubusercontent.com/23065588/158706266-ba3ffca0-e4e6-4b0f-9e5f-30b00cda5117.png)

O aplicativo (cliente) se comunicará com o servidor (REST API) através de requisições no protocolo HTTPS. O servidor está em nuvem e se comunicará com o banco de dados, onde o mesmo estará na mesma máquina onde a REST API estará. Essa proposta foi selecionada para melhor se adequar as requisições financeiras do projeto, já que separar o banco em um outro serviço custará mais.

A forma estruturada nesse diagrama não afeta em nada o cliente, já que os serviços estão isolados e os acessos são feitos através de interfaces. Resalta-se também que, em caso de melhorias futuras do projeto, a separação do banco de dados em um serviço isolado nada afetará no funcionamento e migração da estrutura atual do sistema, pois o processo será, em poucas linhas, isolar o banco em um outro serviço e firmar uma conexão TCP/IP entre os serviços do servidor e banco de dados.
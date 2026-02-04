Antes de começar, certifique-se de ter instalado:

* SDK .NET 8.0 (ou a versão utilizada no projeto)
* Visual Studio 2022
* Git

💻 Como Rodar a Aplicação Localmente

1. Clonar o Repositório

* Abra o terminal CMD e execute:
* git clone https://github.com/Achinitz/ClimaDash.git
* cd nome-do-projeto

2. Configurar o Banco de Dados

* A aplicação utiliza Entity Framework Core com banco de dados In-Memory para fins de teste.
* Não é necessária a instalação de um servidor SQL externo.
* O banco será criado e populado automaticamente ao iniciar a aplicação.

3. Executar via Terminal

* dotnet restore
* dotnet run

4. Executar via Visual Studio
* Abra o arquivo .sln.

Pressione F5 para compilar e rodar.

📊 Utilização e Testes

* Configuração de Cidade: Na tela inicial, utilize o campo de busca/dropdown para definir a cidade a ser monitorada.

* Worker Service: O serviço em segundo plano coleta dados da API OpenWeather automaticamente a cada 15 minutos.

* Carga de Dados: Utilize o botão "Gerar Dados de Teste" no Dashboard para popular o banco com registros históricos e validar os gráficos e filtros.

* Filtros: Utilize os campos de data inicial e final na tabela para segmentar o histórico.

1. Publicação
* Código não públicado em servidor Azure ou AWS.

2. Variáveis de Ambiente
* Certifique-se de configurar a chave da API no ambiente de destino:

##############################################################################################################################

Arquitetura do Sistema: Monitoramento de Clima
O sistema utiliza uma arquitetura baseada em Serviços e Background Tasks, onde a interface do usuário (Web) e o serviço de coleta (Worker) compartilham o mesmo domínio de dados.

Descrição dos Componentes:
1. Camada de Apresentação (ASP.NET Core MVC):

Controllers: Gerenciam as requisições do usuário (Filtros, Troca de Cidade).

Views (Razor/Bootstrap): Renderizam o Dashboard, Gráficos (Chart.js) e Tabelas.

2. Camada de Serviços (Services & Background Tasks):

Weather Service: Cliente HTTP responsável por consumir a API externa (OpenWeather).

Background Worker: Serviço que roda em segundo plano, executando a coleta periódica de dados sem interferir na navegação do usuário.

3. Camada de Dados (Repository Pattern):

Repository: Abstrai a lógica de acesso a dados (Consultas com filtros e salvamento).

Entity Framework Core: ORM que mapeia os objetos para o banco de dados.

In-Memory Database: Banco de dados volátil utilizado para o ambiente de teste, garantindo rapidez e facilidade na execução sem dependências externas.

4. Recursos Externos:

OpenWeather API: Fonte de dados climáticos em tempo real.
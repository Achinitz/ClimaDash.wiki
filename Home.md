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
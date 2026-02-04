🚀 Instruções de Instalação e Deploy
Este documento detalha os passos necessários para configurar o ambiente, executar a aplicação localmente e realizar o deploy.

🛠️ Requisitos Prévios
Antes de começar, certifique-se de ter instalado:

SDK .NET 8.0 (ou a versão utilizada no projeto)

Visual Studio 2022 ou VS Code

Git

💻 Como Rodar a Aplicação Localmente
1. Clonar o Repositório
Abra o terminal e execute:

Bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd nome-do-projeto
2. Configurar o Banco de Dados
A aplicação utiliza Entity Framework Core com banco de dados In-Memory para fins de teste.

Não é necessária a instalação de um servidor SQL externo.

O banco será criado e populado automaticamente ao iniciar a aplicação.

3. Executar via Terminal
Dentro da pasta raiz do projeto, execute:

Bash
dotnet restore
dotnet run
Acesse no navegador: https://localhost:5001 ou http://localhost:5000.

4. Executar via Visual Studio
Abra o arquivo .sln.

Pressione F5 para compilar e rodar.

📊 Utilização e Testes
Configuração de Cidade: Na tela inicial, utilize o campo de busca/dropdown para definir a cidade a ser monitorada.

Worker Service: O serviço em segundo plano coleta dados da API OpenWeather automaticamente a cada 15 minutos.

Carga de Dados: Utilize o botão "Gerar Dados de Teste" no Dashboard para popular o banco com registros históricos e validar os gráficos e filtros.

Filtros: Utilize os campos de data inicial e final na tabela para segmentar o histórico.

🚀 Deploy
Para realizar o deploy da aplicação em um ambiente de produção (Ex: Azure, AWS ou IIS):

1. Publicação
Gere os arquivos binários otimizados:

Bash
dotnet publish -c Release -o ./publish
2. Variáveis de Ambiente
Certifique-se de configurar a chave da API no ambiente de destino:

OpenWeatherSettings:ApiKey: Sua chave da API OpenWeather.

3. Banco de Dados em Produção
Nota: Para ambientes produtivos, recomenda-se alterar o DbContext de In-Memory para SQL Server ou PostgreSQL no arquivo Program.cs.
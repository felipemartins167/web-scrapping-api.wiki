## **Visão Geral**

O objetivo principal deste projeto de API é fornecer suporte a um sistema autônomo baseado em dados extraídos por meio de Web Scraping, utilizando um script em Python desenvolvido pelo usuário [FernandoMS4](https://github.com/FernandoMS4). Esse script coleta informações sobre produtos vendidos em plataformas pré-selecionadas e armazena os dados de forma inteligente em tabelas para posterior análise e uso na aplicação.

## **Especificações Técnicas**

### Tecnologias utilizadas na API

A API foi desenvolvida em C# utilizando o framework ASP.NET Core 9 e executada no ambiente .NET 9. O desenvolvimento foi realizado no Visual Studio, com suporte a outras ferramentas complementares conforme necessário.

A escolha da tecnologia para o desenvolvimento do projeto foi feita pensando principalmente no nível de complexidade que pode ser gerado a partir da mesma e na possibilidade desenvolvimento e demonstração de conhecimento em determinada arquitetura de desenvolvimento.

### Banco de Dados

O banco de dados utilizado no projeto é o MySQL, escolhido devido ao seu baixo custo de licenciamento, desempenho eficiente para consultas e compatibilidade multiplataforma. Embora o ambiente de desenvolvimento seja Windows, a API será hospedada em uma VPS na Hostinger, garantindo escalabilidade e flexibilidade.

### Arquitetura de desenvolvimento

A API foi desenvolvida seguindo o padrão Layered Architecture (Arquitetura em Camadas), garantindo modularidade, organização e manutenção simplificada. A estrutura adotada é descrita abaixo:

**Camada de Apresentação:**

* 📂 Controllers: Responsável por lidar com as requisições HTTP e direcioná-las para os serviços.

**Camada de Aplicação (Serviços e Casos de Uso):**

* 📂 Services/Interfaces: Define contratos para os serviços.
* 📂 Services/Implementations: Implementa os serviços que contêm a lógica de negócio.

**Camada de Domínio:**

* 📂 Domain/Entities: Define as entidades do sistema.
* 📂 Domain/Interfaces: Contém interfaces para camada de regras de negócio específicas e classes padrão essenciais ao sistema, como a principal classe de retorno de dados.
* 📂 Domain/Rules: Contém regras de negócio específicas.

**Camada de Infraestrutura:**

* 📂 Infra/Adapters: Para adaptação de APIs externas ou integrações.
* 📂 Infra/Config: Gerencia configurações do sistema, como acesso simplificado ao appsettings.json.
* 📂 Infra/Constants: Define constantes globais usadas na aplicação.
* 📂 Infra/Extensions: Métodos de extensão para reaproveitamento de código.
* 📂 Infra/Helpers: Contém classes auxiliares, organizadas por funcionalidade (ex.: Email, Criptografia).
* 📂 Infra/Middlewares: Implementação de middlewares para a API.

**Camada de Acesso a Dados:**

* 📂 Data/Context: Contém a classe principal de conexão com o banco de dados.
* 📂 Data/Interfaces: Interfaces para abstração dos repositórios.
* 📂 Data/Models: Modelos de dados mapeados a partir do banco.
* 📂 Data/Repository: Implementação dos repositórios.

## Testes

Os testes foram implementados em uma pasta separada (tests), utilizando a framework MSTest. Foram desenvolvidas duas soluções:

* Testes de unidade: Para validar métodos e regras de negócio isoladamente.
* Testes de integração: Para garantir a comunicação correta entre os componentes do sistema.
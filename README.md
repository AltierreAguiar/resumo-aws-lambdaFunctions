#  Desafio DIO: Processamento Orientado a Eventos com S3, Lambda e DynamoDB


Este repositório consolida meus aprendizados práticos sobre **Arquitetura Orientada a Eventos (Event-Driven Architecture)** na AWS, desenvolvidos durante a [Digital Innovation One (DIO)](https://www.dio.me/). O foco deste projeto é documentar a criação de um pipeline automatizado de upload, processamento e armazenamento estruturado de arquivos sem a necessidade de gerenciar servidores.

---

# Entendendo o Fluxo da Arquitetura

O padrão abordado neste projeto resolve o problema clássico de processamento assíncrono de arquivos. O fluxo de trabalho funciona da seguinte maneira:

1. **Upload (Amazon S3):** Um usuário ou sistema faz o upload de um arquivo (como um `.csv` ou `.json`) para um *Bucket* do Amazon S3.
2. **Gatilho (Trigger):** O S3 detecta a chegada do novo arquivo e emite um evento automático.
3. **Processamento (AWS Lambda):** O evento "acorda" uma função AWS Lambda. A função faz o download do arquivo, lê seu conteúdo, processa as informações (filtragem, formatação, cálculos) na memória.
4. **Armazenamento (Amazon DynamoDB):** A função Lambda envia os dados já limpos e estruturados para uma tabela no Amazon DynamoDB (banco de dados NoSQL), garantindo alta performance de leitura posterior.

---

# Tecnologias e Serviços Utilizados

| Serviço AWS | Papel na Arquitetura |
| :--- | :--- |
| **Amazon S3** | *Simple Storage Service*. Atua como o repositório de objetos e o ponto de entrada (gatilho) do nosso sistema. |
| **AWS Lambda** | O "cérebro" da operação. Executa o código de processamento (em Node.js, Python ou Java) sob demanda, cobrando apenas pelos milissegundos de execução. |
| **Amazon DynamoDB** | Banco de dados NoSQL chave-valor. Recebe os metadados ou os registros processados com latência de milissegundos, ideal para grandes volumes de dados não relacionais. |
| **AWS IAM** | *Identity and Access Management*. Gerencia as permissões vitais (ex: a Lambda precisa de permissão de *Read* no S3 e *Write* no DynamoDB). |

---

# Casos de Uso no Mundo Real

Anotações sobre onde esse padrão de arquitetura brilha em projetos do dia a dia:

* **Sistemas de Gestão (Hospitalidade/Tech):** Uma plataforma de gestão hoteleira, como a Atlas Tec, pode permitir que os administradores façam upload de planilhas CSV contendo o histórico de reservas do mês. A Lambda processa o arquivo e cadastra automaticamente cada hóspede e quarto no DynamoDB, atualizando o painel do sistema instantaneamente.
* **Pipelines de Análise de Dados:** Ingestão de grandes volumes de dados públicos (como registros de saúde e casos epidemiológicos). O arquivo bruto cai no S3, a Lambda extrai apenas as colunas relevantes (como datas e regiões) e salva os indicadores no DynamoDB para serem consumidos por dashboards.
* **Processamento de Imagens:** Um usuário faz o upload de uma foto de perfil. O S3 aciona a Lambda, que gera uma versão em miniatura (thumbnail) da imagem e salva a URL e os metadados da foto no DynamoDB.


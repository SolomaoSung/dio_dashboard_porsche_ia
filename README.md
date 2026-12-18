# Porsche Sales Dashboard

Dashboard interativa desenvolvida em HTML para análise de vendas de veículos Porsche, com foco na visualização de indicadores comerciais e identificação de padrões de vendas.

O projeto utiliza uma base de dados em Excel e apresenta os resultados por meio de KPIs, gráficos interativos e filtros dinâmicos, seguindo uma identidade visual inspirada no site oficial da Porsche Brasil.

## Objetivo do projeto

Desenvolver uma dashboard que permita explorar os dados de vendas e responder a perguntas relevantes para o negócio:

1. Quais são os modelos Porsche mais vendidos?
2. Qual foi o ano com menor volume de vendas?
3. Quais são as 10 cidades com maior número de vendas?

## Dashboard

A dashboard apresenta uma interface minimalista e sofisticada, utilizando uma paleta de cores composta por preto, branco, cinza e vermelho, inspirada na identidade visual da Porsche.

### Principais funcionalidades

- KPIs com indicadores gerais de vendas.
- Gráfico dos modelos mais vendidos.
- Análise do volume de vendas por ano.
- Ranking das 10 cidades com maior número de vendas.
- Filtros interativos que atualizam os indicadores e gráficos automaticamente.

### Filtros disponíveis

- **Porsche Model:** modelo do veículo.
- **Model Year:** ano do modelo.
- **City:** cidade da venda.
- **Pay Method:** método de pagamento.

## Desenvolvimento

### 1. Prompt utilizado

O desenvolvimento da dashboard começou com o seguinte prompt:

> Crie uma dashboard interativa em HTML para análise de vendas de veículos Porsche, utilizando a planilha disponibilizada como fonte de dados.
>
> A dashboard deve conter os seguintes filtros:
> - Modelo da Porsche;
> - Model Year;
> - City;
> - Pay Method.
>
> Perguntas de negócio:
> 1. Quais são os principais modelos de carros vendidos?
> 2. Qual foi o ano com menos vendas?
> 3. Quais são as 10 cidades com maior volume de vendas?
>
> Utilize como referência visual o site Porsche Brasil, com um design elegante, sofisticado, exclusivo e minimalista, utilizando principalmente preto, branco, cinza e vermelho.
>
> Inclua KPIs, gráficos interativos, filtros com atualização automática e um layout responsivo.

Durante a implementação, foram realizados ajustes para melhorar a organização visual, a experiência de navegação e a apresentação dos indicadores.

### 2. Preparação dos dados

A base de dados foi disponibilizada em formato Excel (.xlsx).

Como a planilha já continha colunas dessensibilizadas, não foi necessário realizar um processo adicional de anonimização ou tratamento utilizando ferramentas de programação.

A preparação consistiu em:

- Analisar as colunas disponíveis na planilha.
- Identificar os campos que já estavam dessensibilizados.
- Excluir colunas originais que não deveriam ser utilizadas, mantendo suas respectivas versões dessensibilizadas.
- Selecionar os campos necessários para a construção da dashboard.

Por exemplo, a coluna original `Model` foi desconsiderada, pois a planilha já disponibilizava uma versão dessensibilizada correspondente.

### 3. Ferramentas e tecnologias

| Ferramenta | Aplicação |
|---|---|
| ChatGPT | Apoio no desenvolvimento da dashboard |
| Excel (.xlsx) | Fonte dos dados |
| HTML | Estrutura da dashboard |
| CSS | Estilização e responsividade |
| JavaScript | Interatividade e atualização dos filtros |
| Chart.js | Construção dos gráficos |

### 4. Processo de desenvolvimento

O projeto foi desenvolvido seguindo estas etapas:

1. Análise da estrutura da planilha Excel.
2. Identificação e seleção das colunas dessensibilizadas.
3. Exclusão das colunas originais desnecessárias.
4. Definição das perguntas de negócio e dos indicadores.
5. Desenvolvimento da interface utilizando HTML e CSS.
6. Implementação dos gráficos com Chart.js.
7. Desenvolvimento dos filtros dinâmicos com JavaScript.
8. Ajustes visuais e validação da dashboard.

## Resultado

O resultado é uma dashboard interativa que permite analisar o desempenho das vendas de veículos Porsche por modelo, ano, cidade e método de pagamento.

Além de apresentar indicadores gerais, a solução permite explorar diferentes recortes da base de dados por meio de filtros, facilitando a identificação de tendências e comparações comerciais.

Print da tela:
<img width="1882" height="920" alt="image" src="https://github.com/user-attachments/assets/dc949c6e-d492-4310-a3a5-fdeed43fe412" />

Exemplo de aplicação de filtro:
<img width="1891" height="871" alt="image" src="https://github.com/user-attachments/assets/a797e689-37f3-4ab7-ba85-94c849768778" />


## Observações

- O projeto utiliza uma base de dados disponibilizada para fins de análise.
- Foram utilizadas as colunas dessensibilizadas disponíveis na planilha.
- Os valores monetários são apresentados conforme os dados da coluna de preços.
- O ano utilizado na análise de vendas corresponde ao ano extraído da data da venda. Registros com datas inválidas não são considerados nessa análise.
- A identidade visual é inspirada na Porsche, sem representar uma ferramenta oficial da marca.

**Projeto desenvolvido com foco em análise de dados, visualização de informações e construção de dashboards interativas.**

# Dashboard de Análise de Marketing - Power BI

Este projeto contém um dashboard interativo desenvolvido no **Power BI** para a análise de dados de marketing. O objetivo principal deste projeto é entender o perfil dos clientes, seus padrões de consumo e a efetividade das campanhas de marketing realizadas pela empresa.

## 📁 Estrutura do Projeto

O diretório do projeto contém os seguintes arquivos:

- **`Marketing.pbix`**: O arquivo principal do projeto, contendo o modelo de dados, métricas (funções DAX) e as visualizações interativas do dashboard.
- **`Marketing.pdf`**: Uma versão exportada do dashboard em PDF, ideal para visualização rápida das análises sem a necessidade de ter o Power BI instalado.
- **`dados_marketing.csv`**: A base de dados principal utilizada para alimentar o dashboard.

## 📊 Base de Dados (`dados_marketing.csv`)

O conjunto de dados apresenta diversas informações detalhadas sobre os clientes, divididas nas seguintes categorias principais:

*   **Perfil Demográfico e Socioeconômico:** `ID`, `Ano Nascimento`, `Escolaridade`, `Estado Civil`, `Salario Anual`, `Filhos em Casa`, `Adolescentes em Casa`, `Pais`.
*   **Relacionamento com a Empresa:** `Data Cadastro`, `Dias Desde Ultima Compra`.
*   **Comportamento de Consumo (Gastos):** Gastos categorizados por produtos como `Eletronicos`, `Brinquedos`, `Moveis`, `Utilidades`, `Alimentos` e `Vestuario`.
*   **Canais de Compra e Hábitos:** `Numero de Compras com Desconto`, `Numero de Compras na Web`, `Numero de Compras via Catalogo`, `Numero de Compras na Loja`, `Numero Visitas WebSite Mes`.
*   **Engajamento em Campanhas:** Variáveis booleanas ou contagens indicando a aderência nas campanhas de marketing (`Compra na Campanha 1` até `Compra na Campanha 5`, além da variável alvo geral `Comprou`).

## 🚀 Como Utilizar

1.  **Pré-requisitos:** Para interagir e modificar o dashboard, é necessário ter o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) instalado na sua máquina (disponível gratuitamente para Windows).
2.  **Visualizando o Dashboard:**
    *   Abra o arquivo `Marketing.pbix` no Power BI Desktop.
    *   Caso seja solicitado, atualize a fonte de dados apontando para o arquivo `dados_marketing.csv` localizado na mesma pasta.
3.  **Visualização Rápida:** Caso não tenha o Power BI, você pode abrir o arquivo `Marketing.pdf` no seu navegador ou leitor de PDF de preferência para ver os resultados estáticos da análise.

## 🎯 Possíveis Insights e Análises

Através deste dashboard, é possível responder a perguntas de negócio como:
- Qual o perfil demográfico dos clientes mais engajados e que mais gastam?
- Quais categorias de produtos geram maior receita?
- Qual canal de vendas (Web, Loja Física, Catálogo) é mais efetivo?
- Como diferentes campanhas de marketing performaram e qual foi a taxa de adesão a ofertas com desconto?

---
*Este projeto faz parte de um portfólio de Data Science, focado em demonstrar habilidades de extração de insights, modelagem de dados e visualização da informação voltada para negócios.*

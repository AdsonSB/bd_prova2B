# Retail Analytics | Dashboard Gerencial

Projeto de Banco de Dados II, desenvolvido em HTML5, CSS3 e JavaScript puro.

## Como executar no VS Code

1. Extraia o arquivo ZIP.
2. No VS Code, selecione Arquivo > Abrir Pasta e escolha retail-analytics.
3. Abra index.html no navegador ou utilize a extensão Live Server (Open with Live Server).

Não é necessário instalar Node.js ou configurar o MySQL para visualizar o painel.
O dashboard funciona offline: data.js contém uma cópia dos dados da base original.
Os filtros de mês e loja recalculam os indicadores em JavaScript.

## Arquivos

- index.html: estrutura do dashboard.
- style.css: identidade visual e layout responsivo.
- app.js: cálculos de KPIs, gráficos e filtros.
- data.js: 360 registros e seis lojas da base simulada.
- database/retail_analytics.sql: script original utilizado para gerar os dados (MySQL 8.0+).

**Atenção:** o script SQL recria as tabelas do banco retail_analytics.
Ele é fornecido para conferência acadêmica; não é necessário executá-lo para abrir o dashboard.

## Indicadores

1. Faturamento e impacto dos descontos
2. Volume de vendas, cancelamentos e devoluções
3. Ticket médio com e sem descontos
4. Margem bruta, custos e lucro bruto estimado
5. Faturamento por loja

Período: janeiro a outubro de 2026. A base é fictícia.
O cenário sem descontos mantém as quantidades observadas, não sendo uma previsão.

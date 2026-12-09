# Dashboard Econômico Brasil (projeto Power BI)

Projeto no formato **PBIP** (modelo em TMDL + relatório em PBIR), com os dados puxados direto da API do Banco Central (SGS).

## Como abrir

1. Power BI Desktop → **Arquivo > Opções > Recursos de visualização** → ative **Power BI Project (.pbip)** e **Formato TMDL** (em versões recentes já vêm ativos). Reinicie o Desktop.
2. Abra `DashboardEconomicoBrasil.pbip`.
3. Na primeira carga o Power BI pede a credencial de `api.bcb.gov.br`: escolha **Anônimo** e nível de privacidade **Público**.
4. Clique em **Atualizar**. Os dados vêm de 01/01/2019 até hoje, buscados ano a ano, com novas tentativas automáticas se o servidor do BCB responder com erro 502.
5. Para ter um único arquivo de portfólio: **Arquivo > Salvar como** `.pbix`.

Se uma tabela ainda falhar com erro 502/503, o servidor do BCB está instável: aguarde alguns minutos e atualize de novo. Um erro 304 (cache) é tratado como nova tentativa automática, com um parâmetro extra no endereço para forçar uma busca nova.

## Séries do Banco Central

| Tabela | Série SGS | Conteúdo |
|---|---|---|
| Selic_Diaria | 11 | Taxa Selic diária (% ao dia) |
| Meta_Selic | 432 | Meta Selic definida pelo Copom (% ao ano) |
| CDI_Diario | 12 | Taxa CDI diária (% ao dia) |
| IPCA_Mensal | 433 | IPCA variação mensal (%) |
| Dolar_Venda | 1 | Dólar comercial, venda (R$) |

`Calendar` é gerada no Power Query (2019 até hoje) e se relaciona com todas as tabelas pela data.
Para mudar o período inicial, edite `AnoIni` na consulta `fnBCB` (e a data inicial na consulta `Calendar`).

## Páginas

1. **Visão Geral**: 5 KPIs com tendência e 5 gráficos
2. **Juros**: meta Selic, CDI em 12 meses e por mês, rendimento de R$ 10 mil
3. **Inflação**: IPCA em 12 meses com a faixa da meta (3% ± 1,5 p.p.), por ano e por mês
4. **Câmbio**: dólar com médias móveis de 30 e 90 dias, variação mensal, máxima e mínima, volatilidade
5. **Cruzamentos**: juro real, Selic × dólar, dispersão IPCA × Selic

O filtro de período fica sincronizado entre as páginas.

## Medidas principais (tabela `Medidas`)

- **Juro Real Meta** = (1 + Selic meta) / (1 + IPCA 12m) − 1
- **Juro Real Ex-post** = (1 + CDI 12m) / (1 + IPCA 12m) − 1
- **IPCA 12m** e **CDI Acum 12m**: juros compostos sobre a janela de 12 meses
- **Dólar MM30 / MM90**: médias móveis
- **Volatilidade Dólar**: desvio padrão dos retornos diários × √252
- **Correlação Selic x Dólar** e **Selic x IPCA**: Pearson sobre os pontos mensais

## Paleta

Fundo `#F5F7FA` · cartões `#FFFFFF` · texto `#3A4350` / `#8A94A3` · azul `#3B82C4` · azul claro `#B9D4EE` · cinza `#CBD2DB`

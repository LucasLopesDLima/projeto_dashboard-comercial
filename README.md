# projeto_dashboard-comercial
Projeto de dashboard com ETL via GitHub Actions

## Dashboard

O painel estático fica em `docs/`. Para executar localmente, sirva essa pasta com
um servidor HTTP (o carregamento de `data.json` não funciona ao abrir o HTML via
`file://`):

```powershell
python -m http.server 8000 --directory docs
```

Abra `http://localhost:8000` no navegador. Os tokens de tema estão em
`docs/themes.css`, e os estilos do painel em `docs/dashboard.css`. O botão de
tema alterna entre claro e escuro, salva a preferência no navegador e, quando
não há preferência salva, segue `prefers-color-scheme`.

### Navegação, filtros e exportação

Use **Dashboard** e **Dados** na navegação para alternar entre os indicadores e a
tabela. Os filtros de região, categoria, produto, vendedor, status e intervalo
de datas ficam compartilhados entre as telas. A seleção usa OR dentro de cada
filtro e AND entre filtros diferentes; **Limpar filtros** restaura a visão
completa sem recarregar a página.

A tabela ordena as colunas e pagina os registros renderizados. CSV é gerado em
UTF-8 com BOM e separador `;`; Excel é gerado como `.xlsx` no navegador, sem
bibliotecas adicionais. As duas opções exportam todos os registros filtrados,
independentemente da página visível.

Os filtros usam as dimensões presentes em `docs/data.json`. O formato atual não
inclui canal de venda; não há filtro de canal. Como os KPIs e gráficos são
calculados no navegador a partir do JSON estático, o arquivo de dados inteiro
continua sendo baixado; a paginação limita apenas as linhas da tabela renderizadas.

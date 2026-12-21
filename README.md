# Busca AP · Protótipo do Escopo v2 (Fases 1, 2 e 3)

Wireframe navegável em um único arquivo. Veja no ar em https://samy-andrade.github.io/busca-ap/ ou abra `index.html` no navegador, sem instalação.

- Anúncios e empresas são fictícios, para demonstração. Os anúncios ficam em quatro distritos reais de São Paulo: Santana, República, Santo Amaro e Tatuapé.
- Os dados dos distritos são oficiais e vêm agregados por distrito:
  - Censo 2022 (IBGE/SMUL)
  - ITBI 2026 (Prefeitura de SP)
  - SSP-SP 2025
  - GeoSampa (CC-BY-SA 4.0)
- A tela **Entregas** roda os testes de cálculo e de dados no próprio navegador.
- `ENTREGAS.md` registra o que foi feito em cada fase, o método e as pendências.

## Dados

A pasta `dados/` guarda só os agregados usados pelo protótipo. Os arquivos brutos ficam fora do repositório, por dois motivos:
- passam de 100 MB;
- a base da SSP tem número de boletim e endereço.

Os brutos são:
- guias de ITBI;
- planilhas da SSP;
- camadas do GeoSampa.

Para refazer os agregados, baixe esses arquivos nas fontes listadas em `ENTREGAS.md` e na tela Fontes. Os agregados não contêm identificadores: nem número de BO, nem endereço, nem coordenada de ocorrência, nem SQL.

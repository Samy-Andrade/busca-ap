# Achapê · Protótipo

Todos os apartamentos, do mais recente ao mais antigo. Protótipo navegável em um único arquivo. Veja no ar em https://samy-andrade.github.io/busca-ap/ ou abra `index.html` no navegador, sem instalação.

- **Novidades:** a página abre com todos os anúncios do país, sem filtro.
- **Para mim:** um pop-up opcional monta a ficha e mostra os apartamentos que combinam.
- **Corretoras:** imobiliárias, construtoras e corretores, com nota e fama.
- Anúncios, horários, empresas, corretores e notas são **fictícios**, para demonstração.
- Só a cidade de São Paulo tem dados oficiais de região.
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

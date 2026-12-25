# Busca AP · Registro de entregas das Fases 1, 2 e 3

20/12/2026 · Protótipo `index.html` (HTML, CSS e JS num arquivo só, sem dependências externas)

Nenhuma caixa do Escopo v2 foi marcada. Este protótipo mostra os itens com dados de demonstração. Cada caixa só deve ser marcada depois que a nova experiência for validada.

## Teste executado

O teste sintético roda automaticamente na tela **Entregas** (`#entregas`). Em 20/12/2026, no navegador, os 9 testes passaram:

| Teste | Resultado |
|---|---|
| Aluguel 1.900 + condomínio 480 + IPTU 70 = subtotal 2.450 | Passou |
| 35% da renda líquida → R$ 7.000 de referência | Passou |
| Sem condomínio: subtotal parcial (R$ 1.810) e conclusão suspensa | Passou |
| Água inclusa no condomínio não é somada de novo | Passou |
| IPTU zero entra como R$ 0 e não vira pendência | Passou |
| Price: valor presente das parcelas = valor financiado | Passou |
| SAC: 1ª parcela = amortização + juros do saldo | Passou |
| Obra: saldo = preço − pagamentos à construtora (corrigido) | Passou |
| Compra: renda bruta calculável mesmo com IPTU desconhecido | Passou |

Testes manuais:
- **Larguras e teclado:** desktop a 1280 e 1440 px, sem rolagem horizontal. A navegação por Tab mostra o foco visível.
- **Fichas de busca:** a busca de 2 quartos foi duplicada e a cópia trocada para 3 quartos. A original continuou com 5 resultados e a cópia ficou com 3. A comparação de buscas abriu certo.

## Por tela

A contagem de campos, escolhas e ações aparece de duas formas. Para a tela atual, fica no rodapé. Para todas as telas juntas, fica em `#entregas`, separando o que aparece de uma vez do que só aparece ao expandir.

| Tela | Identificadores | Origem dos dados |
|---|---|---|
| Explorar `#explorar` | AP-01-01, 02, 04, 06, 08, 09, 17 · AP-08-02, 03, 04, 06 · AP-19-01, 05 a 10 | anúncios de demonstração |
| Imóvel + simulação `#imovel-<id>`, `#simular-<id>` | AP-01 (todos) · AP-02-01 a 04, 07 a 13 · AP-03 (todos) · AP-08 · AP-13-01, 02, 04, 10 · AP-19-01 a 15 | anúncio + premissas editáveis |
| Imóvel em construção (`o1`, `o2`) | AP-14 (todos) · AP-17-19 | anúncio + premissas editáveis |
| Imóvel para alugar (`a1`, `a2`, `a3`) | AP-16 (todos) | anúncio |
| Dinheiro inicial (na simulação) | AP-17-01 a 05, 17, 18, 20, 21 | premissas editáveis |
| Chegar lá `#chegar` | AP-02-05, 06, 14, 18, 19, 20, 21 | fichas fictícias + salário mínimo oficial |
| Regiões `#regioes` | AP-08-02 a 05 (AP-09, 10 e 11 ficam para a Fase 3) | demonstração |
| Empresas `#empresas` | AP-12-01, 02, 17, 18, 29, 30 · AP-13-01 a 04 (Fase 3) | demonstração |
| Aprender `#aprender` | recurso anterior preservado | texto do protótipo |
| Salvos `#salvos` | salvos, comparação, notas, convites, acompanhamento da mudança | armazenamento local do navegador |

## Fonte oficial registrada

O salário mínimo usado é R$ 1.621.
- **Ato:** Decreto nº 12.797, de 23/12/2025, vigente desde 01/01/2026.
- **Fonte:** https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/decreto/d12797.htm, consultada em 20/12/2026.
- **Revalidar em janeiro de 2027.**

## Dependências pendentes

- **AP-02-15 a 17:** FGTS, subsídios habitacionais e requisitos de crédito ainda precisam de fonte oficial vigente. Hoje aparecem como limitação e não entram na conta.
- **Regras legais e tributárias:** caução, tolerância de entrega e ITBI estão tratados como premissas editáveis ou como dados do anúncio, sem regra validada.
- **Taxas fictícias:** juros (11% a.a.), INCC (5% a.a.), comprometimento de renda (30% e 35%) e o critério de 3× do aluguel são todos fictícios e editáveis.
- **Fase 3:** AP-04, AP-09 a 12 e AP-18 (IA). Os pontos de atenção usam regras fixas, sem IA.
- **Código anterior:** não havia código do Atlas v1 na pasta. Salvos, comparação, notas, convites, aprendizado e acompanhamento da mudança foram recriados de forma simples.

---

# Fase 2 · 20/12/2026

As seções 04 a 07 e 13 a 17 ganharam telas próprias. Cada imóvel agora tem abas: Resumo e simulação · Preço · Visita · Prédio e garagem · Anunciante · Documentos · Custos até morar. Também entraram duas telas gerais, **Comparar** e **Visitas**.

## Teste executado

Os testes automáticos rodam na tela **Entregas** (`#entregas`). Em 20/12/2026 passaram **17 de 17**: os 9 da Fase 1, que continuam passando, e 8 novos:

| Teste | Resultado | Detalhe |
|---|---|---|
| Preço: mediana do R$/m² de equivalentes com amostra ≥ 5 | Passou | n=6, mediana R$ 7.485/m², diferença +0,2% (c1) |
| Preço: amostra insuficiente suspende a classificação | Passou | o1, n=0 |
| Duplicado: c1 e c4 detectados, e c4 fica fora da amostra de c1 | Passou | valor 390.000 × 395.000; área 52 × 53 m²; condomínio 520 × 540 |
| Histórico: 2 reduções de preço em c1 | Passou | |
| Rendimento bruto = mediana aluguel/m² × área × 12 ÷ preço | Passou | 5,86% ao ano |
| Orçamento: transporte da mudança entra uma vez | Passou | total parcial R$ 2.800 (a2), igual à Fase 1 |
| Orçamento: "não preciso" sai da conta e valor novo entra | Passou | |
| Corretagem sem pagador informado vira pendência | Passou | |

Também testei no navegador, sem nenhum erro no console, se uma informação cadastrada aparece em todas as telas ligadas a ela:
- **Visita:** em c1, marquei "Infiltrações: ruim" e agendei a visita para 09/01/2027. A marcação apareceu nos pontos de atenção do resumo e na linha "Sua visita" de Comparar. A visita apareceu na agenda de Visitas.
- **Documentos:** marquei "Dívidas de IPTU: problema". Apareceu nos pontos de atenção e na linha "Documentos com problema" de Comparar.
- **Custos:** coloquei pintura de R$ 3.000 e o dinheiro inicial passou de R$ 113.166 para R$ 116.166. O valor novo apareceu também na simulação e em Comparar.
- **Largura:** a 1280 px não aparece rolagem horizontal.

## Por tela

| Tela | Identificadores | Origem dos dados |
|---|---|---|
| Preço `#preco-<id>` | AP-04-01 a 05, 07, 08, 10, 12, 13, 14 (AP-04-06, 09 e 11 suspensos) | amostra de demonstração + anúncio |
| Visita `#visita-<id>` | AP-05 (21) · AP-06 (11). Sem vaga no anúncio, a tela mostra só visitantes, motos e bicicletas | anúncio + anotação sua |
| Prédio e garagem `#predio-<id>` | AP-07 (27) · AP-06 segundo o anúncio | anúncio de demonstração |
| Anunciante `#anunciante-<id>` | AP-13 (11) | anúncio + verificação feita por você |
| Documentos `#docs-<id>` | AP-15 (19) · AP-14-09, 10, 21 (obra) · AP-16-03 a 09, 15 (aluguel) · AP-07-23 | checklist + situação marcada por você |
| Custos até morar `#custos-<id>` | AP-17 (21) | premissas + seu orçamento |
| Comparar `#comparar` | AP-19 (15) · AP-04-13 | todas as telas do imóvel |
| Visitas `#visitas` | agenda de visitas | armazenamento local |

## Regras aplicadas

- **Equivalentes:** mesma modalidade, mesmo bairro, mesmo número de quartos e área até 25% maior ou menor. São preços anunciados, não de negócios fechados. Abaixo de 5 equivalentes a classificação fica suspensa. A tela mostra o tamanho da amostra e diz que o valor é a mediana.
- **Duplicado:** mesmo bairro, modalidade, número de quartos e andar, com área até 3 m² diferente. Os anúncios duplicados não entram na amostra.
- **Uma fonte só para cada custo:** mudança e ligações saíram das premissas da simulação e foram para o orçamento da aba Custos. ITBI, cartório e avaliação continuam vindo da simulação. A aba Documentos mostra os mesmos valores.
- **Documentos:** registram só a situação. O protótipo não guarda arquivos nem números de documento.

## Dependências pendentes da Fase 2

- **Amostra de preço:** é fictícia. Antes de valer de verdade, precisa de uma fonte real de anúncios e de negócios fechados (Fase 3).
- **CRECI:** a pessoa consulta e registra o resultado. A consulta automática depende de uma fonte autorizada.
- **Valorização, potencial de valorização e facilidade de revenda (AP-04-06, 09, 11):** suspensos, sem metodologia validada.
- **Checklist de documentos:** é genérico e não substitui orientação jurídica. A tela avisa isso.

---

# Fase 3 · 20/12/2026

As telas e regras das seções 04, 08 a 13 e 18 ficaram prontas, junto com a validação dos dados. **Todos os indicadores continuam fictícios.** Nenhuma fonte real foi integrada. O que existe é o caminho para integrar e validar essas fontes, descrito na tela Fontes.

## Teste executado

Os testes automáticos ficam na tela **Entregas**. Em 20/12/2026 passaram os **25**: 17 das fases anteriores e 8 novos.

| Teste | Resultado | Detalhe |
|---|---|---|
| Segurança: diferença % do bairro contra a cidade | Passou | Vila Aurora, roubos: −20,3% |
| Segurança: cobertura parcial suspende a comparação | Passou | Jardim das Acácias 2025, 8 de 12 meses |
| Confiabilidade: 4 de 5 componentes, pesos redistribuídos | Passou | e1: 70,9 de 100 |
| Confiabilidade: dados insuficientes suspendem a nota | Passou | e2 e e4 |
| Confiabilidade: processos não entram no cálculo | Passou | |
| IA: frases sem fato válido são descartadas | Passou | 1 mantida, 2 descartadas |
| Fatos da análise têm origem e condição; segurança fala do bairro | Passou | |
| Mapa: ligar segurança não liga outras camadas | Passou | |

Também abri 17 telas no navegador e não apareceu nenhum erro no console. Abri todas as seções recolhidas e nenhuma mostrou "NaN", "undefined" ou "null". Testei o mapa a 1280 px.

**Não testado aqui:** a geração de texto com IA e a pesquisa na web. As duas só funcionam dentro do artefato no claude.ai, que pede autorização no primeiro uso. Fora dele, as telas mostram o aviso de indisponível e a análise por regras continua funcionando.

## Por tela

| Tela | Identificadores | Origem dos dados |
|---|---|---|
| Regiões `#regioes`: mapa esquemático com 4 camadas que se ligam separadamente | AP-08-04, 05, 20 · camadas de AP-09, 10, 11 | indicadores fictícios com metadados |
| Bairro `#regiao-va`, `cn`, `pa`, `ja` | AP-04-06, 09, 11 · AP-08-08 a 11, 15 a 20 · AP-09 (15) · AP-10 (25) · AP-11 (16) | indicadores fictícios com metadados |
| Empresas `#empresas` | AP-12-28 · AP-13-05, 06 | empresas fictícias |
| Perfil de empresa `#empresa-e1`…`e4` | AP-12 (30) | empresa fictícia |
| Análise `#analise-<id>` | AP-18 (20) | todas as telas + IA opcional |
| Fontes `#fontes` | validação dos dados · AP-02-15 a 17 · AP-14-06 · AP-15-15 · AP-16-03 | pesquisa assistida + catálogo |

Também mudaram:
- **Resumo do imóvel:** os cartões de segurança e de reputação passaram a usar os indicadores.
- **Comparar:** as mesmas linhas também usam os indicadores.
- **Localização no imóvel:** passou a mostrar trajeto, trânsito e projetos de transporte.

## Regras aplicadas

- **Metadados de cada indicador:** período, unidade geográfica, unidade de medida, cobertura, referência comparativa, fonte, data, validade e condição.
- **Escala dos números:** todos valem para o bairro inteiro, não para o prédio. A tela diz que não são garantia de segurança.
- **Cobertura parcial:** o valor aparece, mas a comparação fica suspensa.
- **Empresas:** notas externas (Reclame Aqui, Google) aparecem como não integradas. O indicador próprio do protótipo e a opinião da pessoa ficam separados. Processos aparecem com fase e desfecho e não entram na nota.
- **Indicador de confiabilidade:** só é calculado com pelo menos 4 de 5 componentes, cada um com uma quantidade mínima de dados.
- **Análise:**
  - Sempre há uma versão por regras fixas, que pode ser auditada.
  - A IA recebe só fatos numerados e não faz contas.
  - Frases que não citam um fato válido são descartadas.
  - A renda pessoal só é enviada se a pessoa marcar a opção.
- **Pesquisa assistida:**
  - As perguntas são genéricas e não levam dados pessoais.
  - Só pode ser validada quando traz fontes.
  - A validação registra quem conferiu e a data.
- **Permissão do artefato:** foi declarada a permissão `sample` com busca na web.

## Dependências pendentes da Fase 3

- **Fontes reais:** integrar as fontes do catálogo da tela Fontes. Antes disso, confirmar licença, cobertura, período, frequência de atualização e metodologia de cada uma. Reclame Aqui e Google exigem autorização.
- **Cidade real:** escolher a cidade. Os bairros, estações e indicadores atuais são inventados.
- **Endereços das fontes:** conferir os endereços do catálogo antes de usar.
- **Regras com fonte oficial:** validar, com fonte e data, as regras de FGTS, subsídios, crédito, caução, tolerância de entrega e ITBI pela pesquisa assistida.

---

# Dados reais de São Paulo · 21/12/2026

Primeiras fontes reais integradas. Elas aparecem na nova tela **Dados de SP** (`#sp`) e estão marcadas como "Integrada" na tela Fontes. Os anúncios e os indicadores de bairro continuam fictícios e ainda não estão ligados a estes dados.

| Fonte | Arquivo | Período | Unidade | Tratamento |
|---|---|---|---|---|
| IBGE, Censo 2022 (tabela SMUL/GEOINFO, Prefeitura de SP) | `dados/populacao_distritos_1950_2022.htm`, atualizado pela Prefeitura em 15/05/2024 | 2010 e 2022 | 96 distritos municipais | Gera `dados/populacao_distritos_2022.json`. A soma dos 96 distritos dá exatamente o total da cidade, 11.451.999. Os valores de 2022 são preliminares. |
| Prefeitura de SP, guias de ITBI pagas | `dados/itbi/GUIAS_DE_ITBI_PAGAS_2026.xlsx`, baixado pela usuária | Guias pagas de jan a out/2026 | Setor fiscal do IPTU | Gera `dados/itbi_apartamentos_2026.json`, só com agregados, sem endereços nem cadastros. Usa 54.165 vendas de 195.294 guias. Aparecem 198 setores com pelo menos 20 vendas; outros 36 ficam de fora por terem menos que isso. |

**Filtro aplicado às guias de ITBI:**
- natureza 1 (compra e venda);
- uso 020 (apartamento em condomínio);
- imóvel 100% transmitido;
- transação a partir de jan/2025;
- área construída de 15 m² ou mais;
- R$/m² entre 1.000 e 60.000.

**Limites dos dados:**
- **Agrupamento por setor fiscal:** o campo "Bairro" da planilha vem vazio em 37% das linhas e muitas vezes traz "TORRE 1" ou "BLOCO A". Por isso o agrupamento usa o setor fiscal, que são os 3 primeiros dígitos do número de cadastro (SQL).
- **Área construída:** a área do IPTU inclui a parte comum do condomínio, então o R$/m² fica abaixo do calculado pela área privativa dos anúncios. Antes de comparar com anúncios, é preciso um fator de conversão validado.
- **Valor da transação:** é declarado pelo contribuinte.

**Teste executado:**
- 28 de 28 testes passaram, incluindo 3 novos:
  - a soma dos distritos bate com o total da cidade;
  - todos os setores exibidos têm o mínimo de vendas e faixa coerente;
  - não há endereço nem número de cadastro nos dados embutidos.
- A busca e a ordenação da tela funcionaram, sem erros no console e sem rolagem horizontal a 1280 px.

**Pendente:**
- **GeoSampa:** o download pede CAPTCHA, então precisa ser baixado manualmente. Ele é necessário para ligar setor fiscal a distrito e para escolas, saúde, riscos e metrô. Licença CC-BY-SA 4.0.
- **SSP-SP:** o site não respondeu daqui.
- **Anúncios em distritos reais:** trocar os bairros fictícios dos anúncios por distritos reais.

---

# São Paulo por distrito · 21/12/2026

A tela **Dados de SP** (`#sp`) agora tem uma seção **Distritos**. Ela traz uma tabela dos 96 distritos, que pode ser buscada e ordenada, e uma ficha para cada distrito. A tabela por setor fiscal e a tabela de população ficaram em seções recolhidas. Os anúncios do protótipo continuam fictícios e ainda não estão ligados aos distritos.

## Novas fontes (baixadas pelo Chrome da usuária, com autorização dela)

| Fonte | Arquivos em `dados/` | Uso |
|---|---|---|
| GeoSampa, Prefeitura de SP (CC-BY-SA 4.0) | `geosampa/`: distritos, quadras fiscais, estações de metrô e trem, UBS, hospitais, educação infantil, ensino fundamental e médio, risco geológico, risco hidrológico, áreas contaminadas | Limites, contagens e ligação quadra → distrito |
| SSP-SP, SP Dados, Dados criminais 2025 | `ssp/SPDadosCriminais_2025.xlsx` (1,16 milhão de linhas no estado) | Ocorrências por distrito |

O GeoSampa pediu CAPTCHA, que a usuária resolveu. Também foi preciso que ela liberasse no Chrome os downloads automáticos do site.

## Método

- **Coordenadas:** todas as camadas estão em SIRGAS 2000 / UTM 23S. As coordenadas da SSP (latitude e longitude) foram convertidas para o mesmo sistema.
  - Conferência em pontos conhecidos: Praça da Sé → Sé, MASP → Bela Vista, estação Tatuapé → Tatuapé, Largo de Pinheiros → Pinheiros.
  - A área somada dos distritos dá 1.523 km².
- **ITBI por distrito:** cada venda foi ligada ao distrito pela quadra fiscal do SQL (setor + quadra), usando o centróide da quadra no mapa.
  - 54.155 vendas ligadas pela quadra, 10 pelo setor e nenhuma de fora.
  - A ligação pelo setor não seria suficiente: em 147 dos 309 setores, menos de 90% da área fica num só distrito.
  - 93 distritos têm 20 vendas ou mais. Em 3 (Marsilac, Parelheiros e São Rafael) a mediana fica suspensa.
- **SSP por distrito:**
  - **Registros usados:** só os de "município da circunscrição" = S.PAULO, 468.050 registros.
  - **Duplicatas:** cada BO conta uma vez por natureza.
  - **Localização:** cada registro foi colocado no distrito pela latitude e longitude do fato. 80% dos registros têm coordenada. Os que não têm ficam de fora, então os números são um piso.
- **Indicadores de crime exibidos e cobertura (registros com local):**

  | Indicador | Cobertura |
  |---|---|
  | Roubos (exceto veículo e carga) | 88% |
  | Furtos (exceto veículo e carga) | 81% |
  | Roubos de veículo | 90% |
  | Furtos de veículo | 85% |
  | Homicídios dolosos e latrocínios | 74% |

- **Indicadores de crime não exibidos:**
  - **Estupro:** nenhum registro tem coordenada (0%), por sigilo.
  - **Lesão corporal dolosa:** só 51% dos registros têm coordenada.
- **Taxa por 100 mil moradores:** usa o Censo 2022. Com menos de 10 casos, a taxa não é mostrada.
  - **Aviso em todos os distritos:** onde muita gente circula sem morar, a taxa fica acima da exposição real de quem mora. Na Sé ela chega a 7.733 roubos por 100 mil, contra 743 na cidade.
- **Equipamentos e riscos:**
  - **Contagem:** o que cai dentro do limite do distrito, pelo ponto ou pelo centróide.
  - **Estações:** só as em operação.
  - **Risco geológico:** sem as áreas encerradas. R3 e R4 contam como risco alto ou muito alto.
  - **Áreas contaminadas:** as "ainda não reabilitadas" são todas menos as reabilitadas.
- **Privacidade:** o protótipo e `dados/distritos_sp.json` guardam só agregados, sem número de BO, endereço, coordenada ou SQL. Há um teste automático que confere isso.

## Teste executado

- **Testes automáticos:** 31 de 31 passaram, incluindo 3 novos:
  - as ocorrências dos distritos somam o total localizado da cidade;
  - a população dos 96 distritos bate com o Censo;
  - o preço só aparece com 20 vendas ou mais.
- **No navegador:** abri 7 telas sem erro no console e sem "NaN", "undefined" ou "Infinity". A 1280 px não houve rolagem horizontal. A ficha do distrito, a busca e a ordenação funcionaram.

## Pendente

- **Anúncios em distritos reais:** ligar os anúncios aos distritos reais, no lugar dos bairros fictícios.
- **Distância até serviços:** calcular a distância de um imóvel até escola, UBS e estação, que hoje é só contagem por distrito.
- **Conversão de área:** validar um fator entre a área privativa dos anúncios e a área construída do IPTU antes de comparar preços.
- **Mais um ano de crimes:** baixar os dados de 2024 da SSP para ver a tendência.

## Anúncios em distritos reais · 21/12/2026

Os quatro bairros fictícios foram trocados por distritos reais. Os anúncios e as empresas continuam fictícios.

| Antes | Agora | Estação dos anúncios |
|---|---|---|
| Vila Aurora | Santana | Santana, Linha 1-Azul |
| Centro Novo | República | República, Linhas 3-Vermelha e 4-Amarela |
| Parque das Águas | Santo Amaro | Adolfo Pinheiro, Linha 5-Lilás |
| Jardim das Acácias | Tatuapé | Tatuapé, Linha 3-Vermelha |

**O que mudou**
- **Mapa de Regiões.** Agora mostra os 96 distritos com limites simplificados do GeoSampa. As camadas são:
  - estações de metrô e trem em operação;
  - segurança por distrito, em relação à cidade;
  - UBS e hospitais;
  - áreas de risco geológico e de alagamento R3 e R4.

  Ao abrir um distrito, o mapa aproxima nele e nos vizinhos.
- **Página do distrito.** Usa só dados oficiais:
  - população (Censo 2022);
  - 6 indicadores de segurança da SSP-SP de 2025, incluindo acidentes de trânsito com vítima, com valores dos distritos vizinhos e cobertura de cada um;
  - equipamentos públicos por 10 mil moradores, comparados com a cidade;
  - riscos mapeados;
  - preço pago do ITBI 2026.

  O que não tem fonte aparece como "Sem fonte integrada". Isso vale para trânsito, projetos, comércio, série histórica, revenda e outros itens. Nenhum número fictício aparece com nome de distrito real.
- **Telas que usam os dados oficiais.** Resumo do imóvel, Comparar, os fatos e regras da análise e a tela Fontes. Os fatos têm a condição "oficial" e a fonte.
- **Regra de segurança.** Com menos de 10 casos, a taxa e a comparação ficam suspensas.

**Testes:** 32 de 32 passam. Os testes novos verificam:
- a taxa real de Santana em relação à cidade;
- a suspensão com menos de 10 casos;
- que cada anúncio está num distrito real e numa estação real desse distrito.

Também conferido: sem NaN ou undefined nas telas, sem estouro lateral em 1280 px e sem identificadores no mapa embutido.

**Ainda é demonstração:**
- os anúncios, a amostra de preços anunciados e o trajeto até a estação;
- a posição dos anúncios no mapa, que fica perto da estação informada e não num endereço.

## Revisão de UX · etapa 1: navegação e página inicial · 21/12/2026

Começa a revisão pedida: nenhuma funcionalidade nova entrou e nenhuma foi removida. Só mudou onde cada coisa fica.

**Arquitetura de navegação**

| Menu principal | Leva a | Subnavegação |
|---|---|---|
| Apartamentos | página inicial e imóveis | abas do imóvel (sem mudança) |
| Regiões | mapa de distritos | Mapa · Todos os distritos |
| Meu plano | Chegar lá | — |
| Minha lista (n) | Salvos | Salvos · Comparar · Visitas |

- O menu principal caiu de 11 para 4 itens.
- O rodapé ganhou "Mais", com Aprender os termos, Empresas e Dados de SP, e "Para a equipe", com Fontes e Entregas.
- Todos os endereços antigos continuam funcionando.
- A faixa de aviso foi encurtada para uma linha.

**Página inicial**
- **Topo:** uma pergunta só, "Quanto você precisaria ganhar para morar aqui?". Tem um botão principal, que abre o exemplo pronto, e um link para o exemplo com dado faltando.
- **Busca:** um seletor de modalidade com 4 opções e um campo de texto.
- **Em "Mais filtros e buscas salvas", fechado por padrão:** quartos, valor máximo, metrô, as fichas de busca, duplicar, comparar buscas e o nome da busca. O resumo mostra quantos filtros estão ativos.
- **Guardar link de outro site:** passou para Minha lista › Salvos, junto da lista de links.

**Números da página inicial, pelo contador do próprio protótipo**

| | Antes | Agora |
|---|---|---|
| Itens no menu principal | 11 | 4 |
| Campos visíveis | 3 | 1 |
| Escolhas visíveis | 3 | 0 |
| Ações visíveis | 29 | 24 |

Das 24 ações que sobraram, 18 são os botões Abrir e Salvar dos 9 cards. Esse é o próximo passo, a prioridade 3: simplificar os cards.

**Conferido:**
- 32 de 32 testes passam.
- 16 rotas sem NaN ou undefined.
- Menu e subnavegação marcam a página atual.
- Sem estouro lateral em 1280 px.
- Os recursos anteriores continuam acessíveis.

**Ainda não validado:** a experiência com pessoas e os 359 itens do escopo.

## Revisão de UX · etapa 2: cards dos apartamentos · 21/12/2026

**O card agora**
- O card inteiro é um único link para o imóvel. Os botões "Abrir" e "Salvar" saíram.
- Salvar continua na página do imóvel ("Salvar imóvel"). O card mostra "salvo" quando o imóvel já está na lista.
- As etiquetas viraram uma linha de texto: modalidade e "anúncio novo" ou "lançamento". A etiqueta "Demonstração" de cada card passou para o título da lista: "9 apartamentos de demonstração".
- **Ordem:** título, preço, metragem · quartos · vagas, distrito · distância do metrô.
- **No pé do card, a resposta principal do produto:** a renda de referência, em renda líquida por mês. Quando falta dado, aparece "suspensa: falta condomínio" ou "falta IPTU mensal", com a mesma regra do simulador.
- Banheiros e a etiqueta "Exemplo completo/incompleto" saíram do card e continuam na página do imóvel e no topo da página inicial.
- A foto ficou mais baixa (16:9).

**Números da página inicial**

| | Etapa 1 | Agora |
|---|---|---|
| Botões e ações visíveis, pelo contador | 24 | 6 |
| Links dos cards | contados dentro dos 24 | 9, um por card |
| Clicáveis por card | 2 | 1 |

O contador do protótipo conta botões, campos e escolhas, mas não conta links simples. Por isso os 9 links dos cards aparecem à parte.

**Conferido:**
- 32 de 32 testes passam.
- Sem erros no console.
- Foco do teclado visível no card inteiro.
- Sem estouro lateral em 1280 px.
- Salvar continua na página do imóvel.

## Revisão de UX · etapa 3: o simulador como protagonista · 21/12/2026

**Nova ordem da página do imóvel**
1. Cabeçalho curto com modalidade, distrito, título, preço e uma linha de características. O botão "Salvar imóvel" fica ao lado.
2. As abas do imóvel, sem mudança.
3. **"Quanto preciso ganhar para morar aqui?"**, aberto desde o início. Antes ficava fechado atrás do botão "Ver a simulação".
4. "Sobre o apartamento": foto, ficha resumida e pontos de atenção.
5. Preço, empresas, região, ficha completa, localização, notas e o restante, como antes.

**O simulador**
- **A resposta vem primeiro, numa frase grande:** "R$ 12.062 líquidos por mês". Logo abaixo aparece a conta que leva a ela: "Assim o subtotal da moradia (R$ 4.222) fica em 35% da renda", com a equivalência em salários mínimos.
- **Quando falta dado:** aparece "Ainda não dá para responder · Falta saber condomínio". As pendências e a pergunta pronta para o anunciante ficam logo abaixo.
- **Comparação com a sua renda:** se a pessoa informou a renda em Meu plano, a página diz se ela cobre a referência, com a folga, ou quanto falta, com o link "Ver como chegar lá". Se não informou, aparece um link para comparar. Esse dado já existia em Meu plano e não é coletado de novo.
- **Números de apoio:** gasto por mês e dinheiro guardado, em dois blocos. O critério ilustrativo de renda bruta fica numa linha.
- **"Ajuste a conta":** só as premissas principais ficam à vista:
  - % da renda para a moradia;
  - entrada, prazo e taxa (compra);
  - garantia (aluguel);
  - seu aluguel atual (obra);
  - contas da casa.

  As demais ficam em "Mais premissas": base do cálculo, critério de renda bruta, sistema de amortização, ITBI, cartório, avaliação, correção da obra, data de entrega, intervalo até a mudança e reserva.
- **Em "Ver a conta item por item":** as tabelas do mês e do dinheiro inicial, o financiamento e o gráfico da obra mês a mês. "Como calculamos" continua no fim.
- As caixas "Mais premissas" e "Ver a conta item por item" continuam abertas depois que uma premissa muda.

**Na página do imóvel (simulação de aluguel a1)**

| | Antes | Agora |
|---|---|---|
| Campos visíveis | 4 | 2 |
| Escolhas visíveis | 3 | 2 |
| Itens só ao expandir | 4 | 7 |

**Conferido:**
- 32 de 32 testes passam.
- Mudar o percentual recalcula a resposta: R$ 12.062 com 35% e R$ 14.073 com 30% (c1).
- "Voltar às premissas iniciais" restaura os valores.
- A comparação com a renda informada aparece nos dois casos, cobre e fica abaixo.
- Sem erros no console e sem estouro lateral em 1280 px.

## Revisão de UX · etapa 4: apresentação das informações · 21/12/2026

O levantamento percorreu 18 telas e mediu a altura, os títulos, os avisos, as tabelas e as repetições de cada uma. Foram corrigidos os quatro problemas que mais pesavam.

1. **Códigos do escopo escondidos para o usuário.** "AP-18-02", "(AP-11-13)" e semelhantes apareciam em títulos e tabelas. Agora ficam escondidos e voltam com o botão "Mostrar códigos do escopo", no rodapé, em "Para a equipe". O mesmo botão mostra o contador "Nesta tela: X campos…", que também era só para a equipe. Em Fontes e Entregas os códigos continuam sempre visíveis, porque ali eles são o conteúdo. A rastreabilidade não se perde: com o botão ligado, a Análise mostra os 20 itens do AP-18.
2. **Metadados em uma linha.** As 5 caixas tracejadas de metadados da página do distrito e do mapa viraram "Sobre estes dados · fonte · período". Unidade geográfica, unidade de medida, cobertura, referência, data, validade e condição continuam completos ao expandir.
3. **Análise em quatro grupos.** Os 20 itens em caixas do mesmo peso foram agrupados:
   - **Em resumo:** o resumo, o nível de confiança, a favor e contra, "Cabe no seu bolso?" e "Combina com o que você quer?".
   - **O que conferir:** atenção, suspeitas, ausentes, perguntas, visita, antes de assinar e confirmar.
   - **Em volta:** empresa, localização, semelhantes e alternativas.
   - **"Sobre esta análise", fechado:** os fatos usados, a origem e a data.

   Altura em 1280 px: de 3.662 px para 2.264 px.
4. **Nome atualizado.** Textos que mandavam a pessoa a "Chegar lá" agora dizem "Meu plano".

**Conferido:**
- 32 de 32 testes passam.
- Nenhum código do escopo visível nas 18 telas de usuário.
- Fontes e Entregas continuam com os códigos.
- Sem sobras de pontuação onde os códigos saíram.
- Sem erros no console e sem estouro lateral em 1280 px.

## Revisão de UX · etapa 5: identidade visual · 21/12/2026

**Decisão:** a identidade foi aplicada no próprio protótipo. Com isso cai a regra do escopo "wireframe cinza". As demais regras continuam valendo: teclado, foco visível, teste em 1280 e 1440 px e separação de dados.

**Base:** o sistema já iniciado no site em Next.js (busca-apartamento, `site/src/app/globals.css`), para os dois projetos falarem a mesma língua visual.
- **Cores.** Branco e cinzas quentes (#F6F6F7, #ECEBEF, #E5E5E9). Uma única família ameixa (#6E4A61, #8E657E, #F1E5ED, #F8F2F6), usada só para ação e seleção: botão principal, link, item atual do menu, aba e opção escolhidas, foco e alfinetes do mapa. Nunca é usada para veredito. O mapa de segurança e as comparações continuam em cinzas neutros.
- **Tipo.** Inter, com system-ui como reserva. Títulos com peso 700 e espaçamento levemente fechado.
- **Forma.** Botões e abas em pílula. Painéis com raio de 14 px e sombra leve. Campos com borda de 1,5 px. Avisos com faixa lateral em vez de tracejado.
- **Marca.** Ícone de casa num quadrado ameixa ao lado de "Busca AP".
- **Página inicial.** O topo ganhou, à direita, a prévia real do exemplo a1: aluguel e encargos de R$ 2.450, com renda de referência de R$ 7.000. Ela mostra o produto em uso no primeiro olhar e é um link para a simulação.
- **Tema escuro.** A mesma ideia à noite, com fundo #17151A e ameixa clara #D7B3CA, ativado pelo tema do aparelho.

**Contraste medido**

| Par | Claro | Escuro |
|---|---|---|
| Texto principal | 14,4:1 | 15,3:1 |
| Texto secundário | 5,0 a 5,5:1 | 6,8:1 |
| Link ameixa | 7,5:1 | 8,8:1 |
| Botão principal | 7,5:1 | 9,6:1 |
| Seleção | 12,7:1 | 11,2:1 |
| Foco | 4,5:1 | 7,5:1 |
| Borda de campo | 3,5:1 | 3,8:1 |

O foco dos campos de texto virou um contorno ameixa de 2 px, porque o anel claro inicial ficava fraco demais.

**Conferido:**
- 32 de 32 testes passam.
- Sem estouro lateral em 1280 e em 700 px.
- Foco visível navegando com Tab.
- Sem erros de código no console.

O carregamento da fonte é bloqueado no visualizador local. Nesse caso a página usa a fonte do sistema.

## Identidade visual Achapê (aprovada) · 21/12/2026

**Decisão:** a identidade "Achapê identidade visual V01" foi aprovada e substitui a identidade provisória da etapa 5. O produto passa a se chamar **Achapê**. O título, a marca e o texto de convite foram atualizados.

**O que entrou**

Cores:
- **Crepúsculo #908ED7:** fundo do topo da página inicial e do ícone.
- **Noite #37274E:** textos, botões principais, logotipo e fachada.
- **Névoa #F9F9FB:** fundo das páginas.
- **Luz #FFCB8E:** reservada ao que foi achado. Aparece só na janela acesa (marca e fachada da prévia) e no botão "Salvo na lista".
- **Telhado #CF8ED7:** apoio, guardado para selo e brindes, ainda sem uso nas telas.
- **Seleção:** tom claro de crepúsculo (#E6E5F7) com contorno #6F6CC4.
- **Vereditos:** nenhuma cor da marca indica veredito. O mapa e as comparações seguem em tons neutros.

Tipografia:
- **Familjen Grotesk:** títulos, preços e valores.
- **Figtree:** textos, filtros e botões.

Marca:
- **Ícone:** acento-telhado sobre uma janela em arco acesa, num quadrado crepúsculo.
- **Palavra:** "achapê" em minúsculas.

Página inicial:
- O topo ficou em crepúsculo.
- A prévia do exemplo ganhou a fachada de janelas em arco, com uma só acesa: "a luz acesa é o achado".

Versão noturna:
- Fundo #241A33, painéis #2F2343, topo em Noite.
- Botões em crepúsculo claro (#B9B7EA) com texto escuro.
- Ativada pelo tema do aparelho.

**Ajuste para acessibilidade:** texto branco sobre Crepúsculo tem só 3,0:1. Por isso, sobre Crepúsculo o texto é sempre Noite (4,5:1), e os botões principais são Noite com texto branco (13,4:1). O Crepúsculo puro não é usado para texto sobre fundo claro (2,8:1).

**Contraste medido**

| Par | Claro | Noturno |
|---|---|---|
| Texto | 12,8:1 | 15,7:1 |
| Texto secundário | 4,8 a 5,3:1 | 8,0:1 |
| Botão principal | 13,4:1 | 8,7:1 |
| Seleção | 10,8:1 | 9,4:1 |
| Foco | 4,6:1 | 8,7:1 |
| Borda de campo | 3,9:1 | 4,3:1 |
| "Salvo" (Noite sobre Luz) | 9,1:1 | — |

**Conferido:**
- 32 de 32 testes passam.
- Sem NaN ou "undefined" nas 18 telas.
- Sem estouro lateral em 1280 e em 400 px.
- As fontes carregam.
- O tema noturno foi verificado.

**Fora do protótipo:** o repositório e o endereço continuam como `busca-ap`. Renomear é decisão da equipe.

---

## Mudança de direção: tudo primeiro, ficha depois · 24/12/2026

Pedido: a pessoa não escolhe nada para começar. Ela entra e vê tudo o que existe, do país inteiro, por ordem de publicação e atualização. O apartamento ideal vem depois, num pop-up simples. A conta usa 80% da renda, não 35%. Faltavam nota, corretoras e fama, e a interface estava confusa.

**O que mudou**
- **Novidades** (página inicial): 309 anúncios fictícios em 41 cidades, dos 26 estados e do DF, do mais recente ao mais antigo, sem filtro ao abrir.
- **Filtros** em janela própria, com contagem ao vivo e etiquetas removíveis.
- **Para mim:** pop-up com dois caminhos (já tenho ideia, ainda não sei) e resultado com o motivo de cada apartamento.
- **80% da renda** em todas as contas e no corte da ficha.
- **Nota Achapê** do apartamento e **fama** da empresa, com regra aberta.
- **Corretoras:** ranking de imobiliárias, construtoras e corretores.
- **Página do imóvel** refeita: três números, nota, quem anuncia e preço antes do simulador.
- **Conta mensal:** entraram estacionamento adicional (AP-03-09), taxas extras (AP-03-10) e manutenção (AP-03-11). O registro da Fase 1 dizia "AP-03 (todos)", e isso estava errado até hoje.
- Nove correções, listadas na seção 15 de `PROJETO_ACHAPE.md`.

**Verificado:** 39 testes passam; 443 telas em 1280 px e 60 em 390 px sem erro de valor nem estouro lateral; Novidades em 1440 px e no tema noturno; filtros, pop-up, salvar e voltar testados com cliques.

**Não verificado:** uso só com teclado, leitor de tela, todas as telas em 1440 px e as fontes da marca nesta versão. Nenhuma caixa do escopo foi marcada.

# Brasil em gráficos

Brasil traduzido em gráficos simples, a partir de dados confiáveis, para que qualquer pessoa se informe de forma mais rápida, clara e eficiente. Fenômenos complexos — sociais, econômicos, da saúde, da política — viram imagens diretas, com fonte e método transparentes, sem exigir conhecimento de estatística.

Coincidir com um período de governo não significa que o governo causou a variação: os indicadores reagem com defasagem a renda, emprego, preços de alimentos, saúde e políticas sociais. As notas de método de cada página detalham limites e causalidade.

## Gráficos

| Arquivo | Indicador | Período | Fontes |
|---|---|---|---|
| [`docs/fome.html`](https://webarthur.github.io/brasil-em-dados/fome.html) | Prevalência de subalimentação (PoU) | 1990–2024 | FAO via Banco Mundial (WDI) |
| [`docs/desnutricao-infantil.html`](https://webarthur.github.io/brasil-em-dados/desnutricao-infantil.html) | Baixa altura em menores de 5 anos (desnutrição crônica) e peso baixo em anos de pesquisa | 1996–2024 | UNICEF/OMS/Banco Mundial (JME via Banco Mundial) |

### Fome — prevalência de subalimentação (PoU), 1990–2024

Maior queda em pontos percentuais: FHC (−5,2 pp), seguida por Lula (−4,6 pp); único aumento: Bolsonaro (+0,9 pp a partir do piso <2,5%). Anos 1990–2000 estimados por spline (barras claras); de 2001, valores anuais oficiais. Triênio 2022–2024 abaixo de 2,5%: Brasil fora do Mapa da Fome.

Acessar: <https://webarthur.github.io/brasil-em-dados/fome.html>

![Gráfico de prevalência de subalimentação (PoU) por presidente, 1990–2024](docs/prints/fome-grafico.png)

### Desnutrição infantil — baixa altura, 1996–2024

Queda inicial com FHC (−4,4 pp) e Lula (−1,4 pp), mínima em 2011–2012 (6,6%), e volta a subir nos governos seguintes (Dilma +0,5 pp; Lula 2023–2024 +0,2 pp), até 8,9% em 2024. Pontos marrons: peso baixo medido em pesquisa (2,8% em 1996, 1,8% em 2007, 3,4% em 2019). Anos 1996–1999 estimados (barras claras).

Acessar: <https://webarthur.github.io/brasil-em-dados/desnutricao-infantil.html>

![Gráfico de baixa altura infantil por presidente, 1996–2024](docs/prints/desnutricao-infantil-grafico.png)

## Estrutura

- Um HTML único por página: dados em JSON embutido (`<script type="application/json" id="dados">`), gráfico em Apache ECharts via CDN jsDelivr, fotos oficiais e bandeiras/símbolos de partidos via Wikimedia Commons.
- Barras coloridas por presidente/partido, com bloquinho sobre cada período (bandeira/símbolo, foto, apelido e diferença entre primeiro e último ano).
- Destaques e bloquinhos usam diferença em **pontos percentuais** (fim − início), nunca variação relativa %.
- Tabela completa logo abaixo do gráfico, com valores ano a ano; fontes e notas metodológicas no rodapé de cada página.

## Fontes (resumo)

Fontes oficiais citadas no rodapé de cada página, conforme o indicador: FAO via Banco Mundial (PoU) e estimativas conjuntas UNICEF/OMS/Banco Mundial — Joint Child Malnutrition Estimates (baixa altura e peso baixo infantil). Licença dos dados: CC BY 4.0 (Banco Mundial/WDI) quando aplicável.

## Prompt Zero-Shot

Prompt usado como ponto de partida para gerar a página de PoU (`fome.html`), em versão curta e genérica, com as decisões necessárias para inferir o gráfico final (destaques em pontos percentuais, bloquinhos sobre as barras, nomes e cores por presidente, ano inicial e ajuste dos anos 90 até a troca de método):

```text
Quero um HTML único, página jornalística simples sobre prevalência de subalimentação (PoU) no Brasil por presidente, de 1990 até o último ano publicado. Use dados confiáveis e mundialmente aceitos — fontes oficiais internacionais, comparáveis entre países, com a fonte sempre citada. Título em pergunta sobre quem reduziu a fome e gravata curta, em 3 frases: significado do indicador, utilidade pública e fonte. Abaixo, 3 cards de destaque usando diferença em pontos percentuais, nunca variação relativa. Gráfico de barras Apache ECharts via CDN, dados em JSON embutido, uma coluna por ano, anos inclinados e valor visível em todas as barras. Sobre a barra do meio de cada governo, bloquinho HTML que acompanha a altura das barras: bandeira/símbolo do partido no topo, foto circular, apelido e só o número da diferença entre fim e início em pontos percentuais, com seta. Nos bloquinhos, mostrar só apelidos: Collor, Itamar, FHC, Lula, Dilma, Temer, Bolsonaro e Lula; nome completo, partido e período ficam na tabela e no tooltip. Sugestão de cores por presidente: Collor verde-petróleo, Itamar laranja, FHC azul, Lula vermelho vivo, Dilma laranja para se distinguir do Lula, Temer verde e Bolsonaro azul-marinho. Como não há série anual oficial nos anos 90 nessa fonte, estimar 1990–2000 por interpolação suave e monotônica, ancorada nas médias trienais da FAO e no valor oficial de 2001, com barras claras; de 2001 em diante, usar só valores anuais oficiais, sem suavizar, marcando a troca de método. Sem asteriscos no gráfico; piso do Mapa da Fome sinalizado. Tabela completa logo abaixo do gráfico, sem toggle, asterisco sobrescrito só na tabela. Rodapé com fontes oficiais e notas curtas de método, limites e causalidade. Objetivo: mostrar, sem distorcer, quem reduziu ou aumentou a fome.
```

## Licença

Código e textos deste repositório estão sob a licença MIT (ver `LICENSE`). Dados e imagens mantêm as licenças das fontes originais citadas em cada gráfico (ex.: Banco Mundial/WDI CC BY 4.0; fotos/bandeiras Wikimedia Commons sob a licença de cada arquivo).

> “A simplicidade é a sofisticação suprema.” — Leonardo da Vinci

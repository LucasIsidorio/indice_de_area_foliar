# Estimativa de Índice de Área Foliar (LAI) com Google Earth Engine e Sentinel-2

## Sobre o projeto

Este projeto utiliza imagens do satélite Sentinel-2 e a plataforma Google Earth Engine (GEE) para estimar a dinâmica temporal do Índice de Área Foliar (*Leaf Area Index – LAI*).

A partir do processamento de imagens de sensoriamento remoto, são calculados valores mensais de LAI, permitindo acompanhar as variações da cobertura vegetal ao longo do tempo.

O projeto também busca fornecer informações para aplicações em modelagem hidrológica, especialmente na parametrização da vegetação no modelo SWAT.

## Objetivos

- Processar imagens Sentinel-2 para uma área de interesse (ROI).
- Calcular o NDVI a partir das bandas espectrais do infravermelho próximo e vermelho.
- Estimar o LAI por meio de uma relação empírica entre NDVI e LAI.
- Construir uma série temporal mensal de LAI.
- Extrair estatísticas espaciais para cada período analisado.
- Exportar os resultados em formato CSV.
- Obter o valor máximo de LAI para auxiliar na parametrização do SWAT.

## Tecnologias e ferramentas

- Google Earth Engine (GEE)
- JavaScript
- Sentinel-2 Surface Reflectance Harmonized
- NDVI (Normalized Difference Vegetation Index)
- LAI (Leaf Area Index)
- SWAT (Soil and Water Assessment Tool)

## Dados utilizados

**Sentinel-2 SR Harmonized**

Coleção: `COPERNICUS/S2_SR_HARMONIZED`

Bandas utilizadas:
- B2: Azul
- B3: Verde
- B4: Vermelho
- B8: Infravermelho próximo (NIR)

As imagens são filtradas espacialmente pela área de interesse e temporalmente pelo período definido no código. Também é aplicado um filtro de cobertura de nuvens inferior a 10%.

## Metodologia

### 1. Seleção e composição das imagens

As imagens Sentinel-2 são selecionadas considerando a área de estudo, o período de análise e a cobertura de nuvens.

É gerada uma composição RGB utilizando a mediana das imagens disponíveis.

### 2. Cálculo do NDVI

O NDVI é calculado utilizando as bandas B8 e B4:

\[
NDVI = \frac{NIR-RED}{NIR+RED}
\]

Pixels com valores negativos de NDVI são mascarados para evitar resultados inválidos na transformação empírica utilizada.

### 3. Estimativa do LAI

A estimativa do Índice de Área Foliar é realizada por meio da seguinte relação empírica:

\[
LAI = 4.546 \times NDVI^{3.496}
\]

A equação é aplicada aos valores positivos de NDVI. Seus coeficientes devem ser considerados em função da cultura e das condições de calibração do modelo.

### 4. Construção da série temporal

É criada uma coleção de imagens mensais. Para cada mês, é calculada a mediana das imagens disponíveis, permitindo obter uma estimativa temporal do LAI.

Os períodos sem imagens disponíveis recebem imagens totalmente mascaradas, evitando a atribuição de valores artificiais.

### 5. Extração estatística e exportação

Para cada imagem mensal, é calculada a mediana espacial do LAI dentro da área de interesse.

Os resultados são organizados em uma tabela contendo:

- Data;
- Ano;
- Mês;
- Número de imagens disponíveis;
- LAI mediano.

A tabela é exportada para o Google Drive em formato CSV.

### 6. Aplicação na modelagem SWAT

O valor máximo da série temporal de LAI é extraído para auxiliar na definição do parâmetro BLAI (*Maximum Leaf Area Index*) do modelo SWAT.

Essa aplicação permite explorar o uso de informações derivadas de sensoriamento remoto para representar a dinâmica da vegetação em modelos hidrológicos.

## Estrutura dos arquivos

```text
gee-lai-sentinel2-swat/
│
├── README.md
├── codigo_gee.js
│
└── resultados/
    ├── composicao_rgb.png
    ├── serie_temporal_lai.png
    └── lai_mensal.csv
```

## Como executar

1. Acesse o [Google Earth Engine Code Editor](https://code.earthengine.google.com/).
2. Importe ou carregue a área de interesse (ROI).
3. Copie o conteúdo do arquivo `codigo_gee.js`.
4. Execute o código no Code Editor.
5. Consulte a série temporal e a tabela no Console.
6. Execute a tarefa de exportação para obter os dados em CSV no Google Drive.

**Observação:** a variável `table` utilizada no código corresponde à área de interesse importada no ambiente do Google Earth Engine.

## Autor

Lucas Isidorio

Graduado em Geografia pela Universidade Estadual de Campinas (UNICAMP) e mestrando no Instituto Agronômico (IAC).

Áreas de interesse: geoprocessamento, sensoriamento remoto, agricultura digital e modelagem ambiental.

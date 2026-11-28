
////////// 1. DEFINIÇÃO DA ROI /////////

var roi = table;

Map.centerObject(roi, 16);

Map.addLayer(roi, {color: 'yellow'}, 'Amostra');


///////// 2. SELEÇÃO DAS IMAGENS SENTINEL-2 ////////////

// Período: janeiro de 2025 a dezembro de 2026

var sentinel = ee.ImageCollection("COPERNICUS/S2_SR_HARMONIZED")
  .select(['B2', 'B3', 'B4', 'B8'])
  .filterDate('2020-01-01', '2026-01-01')
  .filterBounds(roi)
  .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 10));


// Conferir disponibilidade de imagens

print('Total de imagens:', sentinel.size());


////////// 3. COMPOSIÇÃO RGB /////////

// Correção do fator de escala e recorte

var img = sentinel.median()
  .multiply(0.0001)
  .clip(roi);


// Visualização RGB

Map.addLayer(
  img,
  {
    bands: ['B4', 'B3', 'B2'],
    min: 0.0241,
    max: 0.2199
  },
  'RGB'
);


////////// 4. CÁLCULO DO LAI MENSAL //////////

// Criar sequência de meses
// 0 = Primeiro mês
// X = Último mês
/// É IMPORTANTE QUE A DATA SELECIONADA AQUI ESTEJA INCLUSA NO INTERVALO DE TEMPO DAS IMAGENS DA COLEÇÃO SENTINEL

var meses = ee.List.sequence(0, 47);

var laiMensal = ee.ImageCollection.fromImages(

  meses.map(function(mes) {

    mes = ee.Number(mes);

    // Definir intervalo mensal

    var inicio = ee.Date('2021-01-01')
      .advance(mes, 'month');

    var fim = inicio.advance(1, 'month');


    // Selecionar imagens do mês

    var imagensMes = sentinel.filterDate(inicio, fim);


    // Verificar existência de imagens

    var imagemLAI = ee.Image(

      ee.Algorithms.If(

        imagensMes.size().gt(0),

        // Composição mensal pela mediana

        (function() {

          // Calcular NDVI

          var ndvi = imagensMes.median()
            .normalizedDifference(['B8', 'B4'])
            .rename('NDVI');


          // Mascarar pixels com NDVI negativo
          // Evita resultados inválidos na potência fracionária

          var ndviPositivo = ndvi.updateMask(ndvi.gte(0));


          // Converter NDVI em LAI****  OBS: ESSES VALORES DEVEM SER COERENTES COM A CULTURA ANALISADA
          // LAI = 4.546 * NDVI^3.496

          var lai = ndviPositivo
            .pow(3.496)
            .multiply(4.546)
            .rename('LAI');

          return lai;

        })(),

        // Caso não existam imagens no mês:
        // criar imagem totalmente mascarada

        ee.Image.constant(0)
          .rename('LAI')
          .updateMask(ee.Image.constant(0))

      )

    );


    // Registrar propriedades temporais

    return imagemLAI
      .set('system:time_start', inicio.millis())
      .set('mes', inicio.get('month'))
      .set('ano', inicio.get('year'))
      .set('numero_imagens', imagensMes.size());

  })

);


///// 5. CONFERIR DISPONIBILIDADE MENSAL ///// 

print(
  'Número de imagens por mês:',
  laiMensal.aggregate_array('numero_imagens')
);

print(
  'Anos analisados:',
  laiMensal.aggregate_array('ano')
);

///// 6. GRÁFICO DO LAI MENSAL ///// 

var grafico = ui.Chart.image.series({

  imageCollection: laiMensal,

  region: roi,

  reducer: ee.Reducer.median(),

  scale: 10,

  xProperty: 'system:time_start'

}).setOptions({

  title: 'LAI Mensal',

  hAxis: {
    title: 'Período',
    format: 'MMM/yy'
  },

  vAxis: {
    title: 'LAI (m²/m²)',
    viewWindow: {
      min: 0
    }
  },

  lineWidth: 2,

  pointSize: 5,

  colors: ['228B22'],

  legend: {
    position: 'none'
  }

});

print(grafico);


///// 7. EXTRAÇÃO DOS VALORES PARA PLANILHA /////

// Calcular a mediana espacial de cada imagem mensal

var dadosLAI = ee.FeatureCollection(

  laiMensal.map(function(imagem) {

    var estatistica = imagem.reduceRegion({

      reducer: ee.Reducer.median(),

      geometry: roi,

      scale: 10,

      maxPixels: 1e9,

      tileScale: 4

    });


    // Recuperar valor de LAI

    var valorLAI = estatistica.get('LAI');


    // Criar linha da tabela

    return ee.Feature(null, {

      'Data': ee.Date(
        imagem.get('system:time_start')
      ).format('YYYY-MM'),

      'Ano': imagem.get('ano'),

      'Mes': imagem.get('mes'),

      'Numero_imagens': imagem.get('numero_imagens'),

      'LAI_mediano': valorLAI

    });

  })

);


// Conferir tabela no Console

print('Tabela de LAI:', dadosLAI);

print(
  'Propriedades da tabela:',
  dadosLAI.first().propertyNames()
);


///// 8. EXPORTAÇÃO PARA GOOGLE DRIVE ///// 

Export.table.toDrive({

  collection: dadosLAI,

  description: 'LAI_Mensal',

  folder: 'GEE_Export',

  fileNamePrefix: 'LAI_Mensal',

  fileFormat: 'CSV',

  selectors: [
    'Data',
    'Ano',
    'Mes',
    'Numero_imagens',
    'LAI_mediano'
  ]

});


///// 9. CENTRALIZAR ROI ///// 

Map.centerObject(roi, 15);


/// 10. Parâmetros do SWAT

print('BLAI:', dadosLAI.aggregate_max('LAI_mediano'));

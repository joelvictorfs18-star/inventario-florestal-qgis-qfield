# Inventário florestal digital — QGIS e QField

Projeto demonstrativo de Engenharia Florestal e geoprocessamento, integrante do portfólio profissional de Joel Feitosa. A propriedade e todas as medições são fictícias.

## Estrutura

| Camada | Geometria | Registros |
|---|---|---:|
| Propriedade | Polígono | 1 |
| Talhões florestais | Polígono | 12 |
| Parcelas amostrais | Polígono | 48 |
| Árvores inventariadas | Ponto | 1884 |
| Hidrografia | Linha | 1 |
| Estradas | Linha | 4 |
| Vegetação nativa | Polígono | 5 |
| Controle de campo | Polígono | 48 |

A propriedade demonstrativa possui 100,69 ha, com Pinus taeda e Eucalyptus grandis. A base utiliza sete relações por UUID, formulários em abas, domínios, restrições e simbologia temática. A área basal individual é calculada a partir do DAP e o volume usa fatores de forma demonstrativos, sem calibração comercial.

## Utilização

Pacote: `Inventario_Florestal_QGIS_QField_Joel_Feitosa.zip`. Após disponibilização do ZIP no repositório, extraia o QGZ e o GeoPackage juntos e abra o projeto no QGIS. SRC EPSG:31982. A abertura e integridade foram verificadas no QGIS 3.40.6; a utilização no QField móvel e a sincronização ainda não foram testadas.

**Dados exclusivamente fictícios, sem validade territorial, ambiental ou comercial.**

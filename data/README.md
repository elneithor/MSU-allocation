# Data

The notebooks read two files from this folder. The column and item names follow the original records (in Portuguese);
the notebooks translate them to English right after reading.

## `stock_movements.csv` (separator `;`)
Stock movements of each item.

| column | meaning |
|---|---|
| `data` | date (YYYY-MM-DD) |
| `nome_produto` | item name |
| `qtd_entrada` | units received |
| `qtd_saida` | units issued |
| `saldo_diario` | units received − units issued |
| `saldo_acumulado` | cumulative stock level (units) |

## `item_volume_weight.csv` (separator `,`)

| column | meaning |
|---|---|
| `Item` | item name |
| `vol_un` | unit volume (m³) |
| `peso_un` | unit weight (kg) |

## Item names

| original | English | SKU |
|---|---|---|
| Cesta básica | Food basket | 0 |
| Cobertor | Blanket | 1 |
| Colchão | Mattress | 2 |
| Kit Limpeza | Cleaning kit (hazardous) | 3 |
| Água sanitária | Bleach (hazardous) | 4 |

## Example data
The original stock records belong to the São Paulo State Civil Defense and are not distributed in this repository.
`example/` contains **synthetic** files with the same structure, so the code can be executed end to end.
To run with them, copy both files from `data/example/` to `data/`.
Results obtained with the synthetic data do **not** reproduce the values reported in the article.

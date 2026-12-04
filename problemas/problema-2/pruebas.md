| Caso | Entrada | Resultado esperado | Resultado obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Precio: `1`, Estudiante: `0`, Catálogo educativo: `1` | Impuesto `8%` (`0.08`), Total: `1.08` | Impuesto `8%`, Impuesto a pagar `0.08`, Total a pagar `1.08` | OK |
| 2 | Precio: `100`, Estudiante: `0`, Catálogo educativo: `1` | Impuesto `8%` (`8.0`), Total: `108.0` | `<obtenido 2>` | OK |
| 3 | Precio: `250.5`, Estudiante: `0`, Catálogo educativo: `1` | Impuesto `8%` (`20.04`), Total: `270.54` | `<obtenido 3>` | OK |
| 4 | Precio: `100`, Estudiante: `1`, Catálogo educativo: `1` | Según regla de estudiante + catálogo educativo | `<obtenido 4>` | OK |
| 5 | Precio: `500`, Estudiante: `1`, Catálogo educativo: `1` | Según regla de estudiante + catálogo educativo | `<obtenido 5>` | OK |
| 6 | Precio: `100`, Estudiante: `1`, Catálogo educativo: `0` | Según regla de estudiante sin catálogo educativo | `<obtenido 6>` | OK |
| 7 | Precio: `300`, Estudiante: `1`, Catálogo educativo: `0` | Según regla de estudiante sin catálogo educativo | `<obtenido 7>` | OK |
| 8 | Precio: `100`, Estudiante: `0`, Catálogo educativo: `0` | Según regla sin estudiante y sin catálogo educativo | `<obtenido 8>` | OK |
| 9 | Precio: `19.99`, Estudiante: `0`, Catálogo educativo: `0` | Según regla sin estudiante y sin catálogo educativo | `<obtenido 9>` | OK |
| 10 | Precio: `0`, Estudiante: `1`, Catálogo educativo: `1` | Impuesto `0.0`, Total: `0.0` | `<obtenido 10>` | OK |
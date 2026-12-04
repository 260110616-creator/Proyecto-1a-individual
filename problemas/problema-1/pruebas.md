# Pruebas — Problema 1 (T08)

Programa probado: `problemas/problema-1/src/Problema1.java`  
Compilación y ejecución:

```bash
mkdir -p /tmp/build-p1
javac -d /tmp/build-p1 problemas/problema-1/src/Problema1.java
java -cp /tmp/build-p1 Problema1
```

## Registro de 10 casos de prueba

| Caso | Entrada ($x_1, y_1, x_2, y_2$) | Resultado esperado | Resultado obtenido | Estado (`OK` / Corrección) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `0, 0, 0, 0` | `0.0` | `0.0` | `OK` |
| 2 | `0, 0, 3, 4` | `5.0` | `5.0` | `OK` |
| 3 | `1, 2, 4, 6` | `5.0` | `5.0` | `OK` |
| 4 | `-3, -4, 0, 0` | `5.0` | `5.0` | `OK` |
| 5 | `-2, 5, 4, -3` | `10.0` | `10.0` | `OK` |
| 6 | `2, 3, 7, 3` | `5.0` | `5.0` | `OK` |
| 7 | `4, -1, 4, 6` | `7.0` | `7.0` | `OK` |
| 8 | `1.5, 2.5, 4.5, 6.5` | `5.0` | `5.0` | `OK` |
| 9 | `-1.5, -2.5, -4.5, -6.5` | `5.0` | `5.0` | `OK` |
| 10 | `100, 200, 100, 205` | `5.0` | `5.0` | `OK` |

## Correcciones realizadas (si aplicó)
- Ninguna; los 10 casos de prueba arrojaron la distancia esperada sin errores de cálculo ni de lectura.
-

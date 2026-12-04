# Problema 1: Distancia entre dos puntos

## Descripción
Programa en Java que calcula la distancia euclidiana entre un punto inicial P1(x1, y1) y un punto final P2(x2, y2) en el plano cartesiano.

## Entradas
- `xInicial` (`double`): Coordenada en el eje X del punto inicial P1.
- `yInicial` (`double`): Coordenada en el eje Y del punto inicial P1.
- `xFinal` (`double`): Coordenada en el eje X del punto final P2.
- `yFinal` (`double`): Coordenada en el eje Y del punto final P2.

## Lógica y cálculo
1. Se lee cada coordenada desde la consola mediante `Scanner`.
2. Se calcula el desplazamiento en cada eje:
   - `cambioX = xFinal - xInicial`
   - `cambioY = yFinal - yInicial`
3. Se obtiene la distancia entre P1 y P2 aplicando el teorema de Pitágoras (`Math.hypot` / raíz cuadrada de `cambioX^2 + cambioY^2`).

## Salida
Muestra en consola el valor numérico de la distancia calculada entre los dos puntos.

## Compilación y ejecución
Desde la carpeta raíz del repositorio (`Proyecto-1a-individual`):

```bash
mkdir -p /tmp/build-p1
javac -d /tmp/build-p1 problemas/problema-1/src/Problema1.java
java -cp /tmp/build-p1 Problema1
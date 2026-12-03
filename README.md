# Compromiso de sesiones de clientes (Python)

Programa en Python que evalúa el **nivel de compromiso** (Alto, Medio o Bajo) de sesiones de clientes en una plataforma digital.
Evaluación Final POA - Fundamentos de Programación (código 213022), UNAD.

## Datos de entrada

Una matriz (lista de listas) con una sesión por fila, con el formato:

```
[ID del cliente, duración de la sesión (segundos), número de clics]
```

## Reglas de clasificación

| Compromiso | Condición |
|---|---|
| Alto | duración > 180 segundos **y** clics > 8 |
| Bajo | duración < 60 segundos **o** clics < 3 |
| Medio | cualquier otro caso |

## Cómo ejecutarlo

```
python compromiso_sesiones.py
```

## Ejemplo de salida

```text
----- Informe de compromiso de sesiones -----
ID cliente  Duración (s)  Clics   Compromiso
----------------------------------------------
101         240           12      Alto
102         45            10      Bajo
103         120           5       Medio
104         200           2       Bajo
105         181           9       Alto
106         180           9       Medio
107         60            3       Medio
108         300           8       Medio
```

## Estructura del código

- `validar_dato(nombre, valor)`: comprueba que un dato sea un número finito mayor o igual a 0.
- `clasificar_compromiso(duracion, clics)`: función principal; retorna "Alto", "Medio" o "Bajo".
- `generar_informe(matriz)`: recorre la matriz y muestra el ID de cada cliente con su clasificación. Si una fila tiene datos inválidos, informa el motivo y continúa.

Las sesiones 106, 107 y 108 de la matriz son casos borde (justo en el límite de una condición).

## Autora

Heidy Daniela Suaza Peláez - Ingeniería en Inteligencia Artificial y Ciencia de Datos - UNAD.
Apoyo de IA: Claude (Anthropic), como herramienta de apoyo; el código fue revisado, probado y es sustentado por la estudiante.

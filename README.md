# compromiso-sesiones-python
# ============================================================
# Evaluación Final POA - Fundamentos de Programación (213022)
# Nombre del estudiante: Heidy Daniela Suaza Peláez
# Programa: Ingeniería en Inteligencia Artificial y Ciencia de Datos
# Apoyo de IA: Claude (Anthropic), como herramienta de apoyo; el código
#              fue revisado, probado y es sustentado por la estudiante.
#
# Problema 1: Nivel de compromiso de sesiones de clientes
# ============================================================

import math

# --- Constantes: umbrales de la lógica de negocio ---
DURACION_ALTA = 180   # segundos: compromiso Alto si la duración es MAYOR a este valor
CLICS_ALTOS = 8       # compromiso Alto si los clics son MÁS de este valor
DURACION_BAJA = 60    # segundos: compromiso Bajo si la duración es MENOR a este valor
CLICS_BAJOS = 3       # compromiso Bajo si los clics son MENOS de este valor

# --- Matriz de sesiones: [ID del cliente, duración en segundos, número de clics] ---
SESIONES = [
    [101, 240, 12],   # Alto
    [102, 45, 10],    # Bajo (duración menor a 60)
    [103, 120, 5],    # Medio
    [104, 200, 2],    # Bajo (menos de 3 clics)
    [105, 181, 9],    # Alto (justo por encima de los límites)
    [106, 180, 9],    # Medio (borde: 180 no es mayor a 180)
    [107, 60, 3],     # Medio (borde: 60 no es menor a 60 y 3 no es menor a 3)
    [108, 300, 8],    # Medio (borde: 8 no es mayor a 8)
]


def validar_dato(nombre, valor):
    """Valida que un dato sea un número finito mayor o igual a 0.

    Parámetros:
        nombre (str): nombre del dato, para el mensaje de error.
        valor: dato a validar.
    Lanza:
        ValueError: si no es un número (o es booleano), si es infinito o NaN,
        o si es negativo.
    """
    if isinstance(valor, bool) or not isinstance(valor, (int, float)):
        raise ValueError(f"{nombre} debe ser un número (se recibió {valor!r})")
    if not math.isfinite(valor) or valor < 0:
        raise ValueError(f"{nombre} debe ser un número finito mayor o igual a 0 (se recibió {valor})")


def clasificar_compromiso(duracion, clics):
    """Clasifica el nivel de compromiso de una sesión.

    Reglas:
        - "Alto":  duración > 180 segundos y clics > 8
        - "Bajo":  duración < 60 segundos o clics < 3
        - "Medio": cualquier otro caso

    Parámetros:
        duracion (int o float): duración de la sesión en segundos.
        clics (int o float): número de clics de la sesión.
    Retorna:
        str: "Alto", "Medio" o "Bajo".
    Lanza:
        ValueError: si la duración o los clics no son datos válidos.
    """
    validar_dato("la duración", duracion)
    validar_dato("el número de clics", clics)

    if duracion > DURACION_ALTA and clics > CLICS_ALTOS:
        return "Alto"
    elif duracion < DURACION_BAJA or clics < CLICS_BAJOS:
        return "Bajo"
    else:
        return "Medio"


def generar_informe(matriz):
    """Imprime el informe de compromiso: ID del cliente y su clasificación final.

    Recorre la matriz fila por fila. Si una fila tiene datos inválidos,
    se informa el motivo y se continúa con la siguiente.

    Parámetros:
        matriz (list): lista de sesiones [ID, duración, clics].
    """
    print("----- Informe de compromiso de sesiones -----")
    if not matriz:
        print("No hay sesiones para evaluar.")
        return

    print(f"{'ID cliente':<12}{'Duración (s)':<14}{'Clics':<8}Compromiso")
    print("-" * 46)
    for numero_fila, sesion in enumerate(matriz, start=1):
        try:
            if not isinstance(sesion, (list, tuple)) or len(sesion) != 3:
                raise ValueError("la sesión debe tener 3 datos: ID, duración y clics")
            id_cliente, duracion, clics = sesion
            compromiso = clasificar_compromiso(duracion, clics)
            print(f"{str(id_cliente):<12}{str(duracion):<14}{str(clics):<8}{compromiso}")
        except ValueError as error:
            print(f"Fila {numero_fila} omitida: {error}")


generar_informe(SESIONES)

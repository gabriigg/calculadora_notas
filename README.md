# calculadora_notas.ipynb

# 1) Define una lista con 5 puntuaciones (1 a 100)
puntuaciones = [78, 92, 85, 67, 90]  # puedes cambiarlas si quieres

# 2) Función: promedio con bucle for
def calcular_promedio_puntuaciones(lista_puntuaciones):
    total = 0
    conteo = 0
    for p in lista_puntuaciones:
        total += p
        conteo += 1
    # Evita división por cero si la lista estuviera vacía
    return total / conteo if conteo > 0 else 0

# 3) Función: puntuación máxima con bucle for
def calcular_puntuacion_maxima(lista_puntuaciones):
    if not lista_puntuaciones:
        return None
    maxima = lista_puntuaciones[0]
    for p in lista_puntuaciones[1:]:
        if p > maxima:
            maxima = p
    return maxima

# 4) Función: total con bucle for
def calcular_total_puntuaciones(lista_puntuaciones):
    total = 0
    for p in lista_puntuaciones:
        total += p
    return total

# (Opcional, por si también te piden mínima en la descripción)
def calcular_puntuacion_minima(lista_puntuaciones):
    if not lista_puntuaciones:
        return None
    minima = lista_puntuaciones[0]
    for p in lista_puntuaciones[1:]:
        if p < minima:
            minima = p
    return minima

# 5) Llamadas y salida formateada
total = calcular_total_puntuaciones(puntuaciones)
promedio = calcular_promedio_puntuaciones(puntuaciones)
maxima = calcular_puntuacion_maxima(puntuaciones)
minima = calcular_puntuacion_minima(puntuaciones)  # opcional

print("Puntuaciones:", puntuaciones)
print(f"Total: {total}")
print(f"Promedio: {round(promedio, 2)}")
print(f"Máxima: {maxima}")
print(f"Mínima: {minima}")  # opcional

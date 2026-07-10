# Matriz con 4 recursos y horas trabajadas de lunes a viernes
# Formato: [Nombre, Lunes, Martes, Miércoles, Jueves, Viernes]
recursos = [
    ["Ana", 8, 9, 8, 7, 8],
    ["Luis", 10, 9, 10, 8, 9],
    ["María", 7, 8, 7, 8, 7],
    ["Carlos", 9, 9, 9, 9, 9]
]

# Función para calcular total de horas y clasificar jornada
def clasificar_jornada(recurso):
    nombre = recurso[0]
    horas = sum(recurso[1:])  # suma de lunes a viernes
    if horas > 40:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario Estándar"
    return nombre, horas, clasificacion

# Programa principal: recorrer matriz y mostrar resultados
print("📊 Reporte de Horas Semanales\n")
for r in recursos:
    nombre, horas, clasificacion = clasificar_jornada(r)
    print(f"{nombre}: {horas} horas → {clasificacion}")

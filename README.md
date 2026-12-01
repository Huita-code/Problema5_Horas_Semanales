# PROBLEMA 5: CALCULO DE HORAS SEMANALES DE TRABAJADORES
# Matriz con los nombres de los recursos y sus horas trabajadas
# Formato: [Nombre, Lunes, Martes, Miercoles, Jueves, Viernes]

matriz_trabajadores = [
    ["Carlos", 8, 8, 8, 8, 8],
    ["Laura", 9, 9, 9, 9, 8],
    ["Andres", 7, 8, 8, 7, 8],
    ["Diana", 10, 9, 9, 8, 8]
]


# Funcion para calcular las horas y clasificar la jornada
def calcular_jornada(horas):
    """Calcula el total semanal y clasifica la jornada del recurso."""
    total_horas = sum(horas)

    if total_horas > 40:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario estandar"

    return total_horas, clasificacion


# Programa principal
print("==============================================")
print("       REPORTE DE HORAS SEMANALES")
print("==============================================")

for trabajador in matriz_trabajadores:
    nombre = trabajador[0]
    horas = trabajador[1:]

    total, clasificacion = calcular_jornada(horas)

    print("----------------------------------------------")
    print("Recurso:", nombre)
    print("Total de horas:", total)
    print("Clasificacion:", clasificacion)

print("----------------------------------------------")
print("       FIN DEL REPORTE")
print("==============================================")

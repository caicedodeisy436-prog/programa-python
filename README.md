Python
# Matriz del menú
# [Nombre del Producto, Categoría, Precio Base]

menu = [
    ["Hamburguesa", "Comida", 25000],
    ["Pizza", "Comida", 30000],
    ["Gaseosa", "Bebida", 8000],
    ["Jugo Natural", "Bebida", 12000],
    ["Helado", "Postre", 15000],
    ["Pastel", "Postre", 18000]
]

# Categoría objetivo y umbral
categoria_objetivo = "Comida"
umbral_precio = 20000

# Función para calcular el precio final
def calcular_precio_final(categoria, precio):
    
    if categoria == categoria_objetivo and precio > umbral_precio:
        descuento = precio * 0.15
        precio_final = precio - descuento
    else:
        precio_final = precio

    return precio_final

# Mostrar resultados
print("MENÚ DEL RESTAURANTE")
print("-" * 50)

for producto in menu:
    nombre = producto[0]
    categoria = producto[1]
    precio_base = producto[2]

    precio_final = calcular_precio_final(categoria, precio_base)

    print(f"Producto: {nombre}")
    print(f"Categoría: {categoria}")
    print(f"Precio Base: ${precio_base}")
    print(f"Precio Final: ${precio_final}")
    print("-" * 50)

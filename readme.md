# Guía Básica de Python para Procesamiento de Archivos CSV
## Curso de Programación - Manejo de Archivos y Datos Contables

---

## 1. CONCEPTOS FUNDAMENTALES

### 1.1 Importar Bibliotecas

```python
# Importar una biblioteca completa
import pandas as pd

# Importar desde Google Colab
from google.colab import drive

# Importar módulo del sistema
import os
```

**Explicación:** `import` permite usar código ya escrito por otros programadores.

---

## 2. MANEJO DE ARCHIVOS CON `open()` (Método Tradicional)

### 2.1 Abrir y Leer un Archivo

```python
# Abrir archivo para lectura
with open('datos.txt', 'r') as archivo:
    contenido = archivo.read()
    print(contenido)
```

**Explicación:**
- `with open()`: Abre el archivo y lo cierra automáticamente
- `'r'`: Modo lectura (read)
- `'w'`: Modo escritura (write)
- `as archivo`: Crea una variable para trabajar con el archivo

### 2.2 Leer Línea por Línea

```python
# Ejemplo básico
with open('datos.txt', 'r') as archivo:
    for linea in archivo:
        print(linea)
```

```python
# Ejemplo con CSV
with open('ventas.csv', 'r') as archivo:
    encabezado = archivo.readline()  # Lee primera línea
    print(encabezado)
    
    for linea in archivo:  # Lee resto de líneas
        print(linea.strip())  # .strip() quita espacios
```

### 2.3 Procesar CSV Manualmente

```python
# Leer CSV y separar por comas
with open('productos.csv', 'r') as archivo:
    encabezado = archivo.readline().strip().split(',')
    print(f"Columnas: {encabezado}")
    
    for linea in archivo:
        datos = linea.strip().split(',')
        producto = datos[0]
        precio = float(datos[1])
        print(f"{producto}: ${precio}")
```

**Ejemplo completo:**
```python
# productos.csv contiene:
# nombre,precio,cantidad
# Martillo,15.50,10
# Destornillador,8.00,25

with open('productos.csv', 'r') as archivo:
    encabezado = archivo.readline().strip().split(',')
    idx_nombre = encabezado.index('nombre')
    idx_precio = encabezado.index('precio')
    
    for linea in archivo:
        datos = linea.strip().split(',')
        nombre = datos[idx_nombre]
        precio = float(datos[idx_precio])
        print(f"{nombre}: ${precio:.2f}")
```

**Salida:**
```
Martillo: $15.50
Destornillador: $8.00
```

### 2.4 Escribir en un Archivo

```python
# Crear nuevo archivo
with open('salida.txt', 'w') as archivo:
    archivo.write('Hola Mundo\n')
    archivo.write('Segunda línea\n')
```

```python
# Escribir CSV
with open('reporte.csv', 'w') as archivo:
    archivo.write('codigo,total\n')  # Encabezado
    archivo.write('001,100.50\n')
    archivo.write('002,200.75\n')
```

---

## 3. ESTRUCTURAS DE DATOS

### 3.1 Variables Simples

```python
# Contadores
total_registros = 0
total_cuentas = 0

# Acumuladores
suma_debe = 0.0
suma_haber = 0.0

# Texto
cuenta_actual = "101"
```

### 3.2 Listas

```python
# Crear lista vacía
resultados = []

# Agregar elementos
resultados.append(100)
resultados.append(200)
print(resultados)  # [100, 200]

# Lista con datos mixtos
registro = ['cuenta01', 500.00, 300.00]
resultados.append(registro)
```

**Ejemplo práctico:**
```python
ventas = []
ventas.append(['Enero', 1000])
ventas.append(['Febrero', 1500])
ventas.append(['Marzo', 1200])

for venta in ventas:
    mes = venta[0]
    monto = venta[1]
    print(f"{mes}: ${monto}")
```

### 3.3 Diccionarios

```python
# Crear diccionario
cuenta = {
    'codigo': '101',
    'debe': 1000.0,
    'haber': 500.0
}

# Acceder a valores
print(cuenta['codigo'])  # '101'
print(cuenta['debe'])    # 1000.0

# Modificar valores
cuenta['debe'] = 1500.0

# Agregar nuevas claves
cuenta['saldo'] = cuenta['debe'] - cuenta['haber']
```

**Ejemplo práctico - Diccionario de diccionarios:**
```python
# Almacenar múltiples cuentas
cuentas = {}

# Agregar cuenta
cuentas['101'] = {
    'nombre': 'Caja',
    'debe': 5000.0,
    'haber': 2000.0
}

cuentas['201'] = {
    'nombre': 'Proveedores',
    'debe': 1000.0,
    'haber': 3000.0
}

# Recorrer diccionario
for codigo, datos in cuentas.items():
    print(f"Cuenta {codigo}: {datos['nombre']}")
    saldo = datos['debe'] - datos['haber']
    print(f"  Saldo: {saldo}")
```

---

## 4. OPERACIONES CON STRINGS

### 4.1 Métodos Básicos

```python
texto = "  Hola Mundo  "

# Quitar espacios
texto.strip()      # "Hola Mundo"
texto.lstrip()     # "Hola Mundo  "
texto.rstrip()     # "  Hola Mundo"

# Separar por delimitador
datos = "Juan,25,Lima"
lista = datos.split(',')  # ['Juan', '25', 'Lima']

# Unir lista
items = ['A', 'B', 'C']
resultado = ','.join(items)  # "A,B,C"

# Mayúsculas/Minúsculas
texto.upper()      # "  HOLA MUNDO  "
texto.lower()      # "  hola mundo  "
```

### 4.2 Buscar en String

```python
texto = "codigo,debe,haber"

# Encontrar índice
indice = texto.index('debe')  # 7

# Lista contiene elemento
lista = ['codigo', 'debe', 'haber']
if 'debe' in lista:
    print("Encontrado")

# Índice en lista
idx = lista.index('debe')  # 1
```

---

## 5. CONVERSIÓN DE TIPOS

```python
# String a número
texto = "123"
numero = int(texto)      # 123
decimal = float("45.67") # 45.67

# Número a string
numero = 100
texto = str(numero)      # "100"

# Con formato
precio = 1234.56
texto = f"{precio:.2f}"  # "1234.56"
```

---

## 6. ESTRUCTURAS DE CONTROL

### 6.1 Condicionales

```python
saldo = 1000

if saldo > 0:
    print("Saldo positivo")
elif saldo < 0:
    print("Saldo negativo")
else:
    print("Saldo en cero")
```

**Ejemplo contable:**
```python
debe = 5000
haber = 3000
saldo = debe - haber

if saldo > 0:
    activo = saldo
    pasivo = 0
else:
    activo = 0
    pasivo = abs(saldo)  # abs() = valor absoluto

print(f"Activo: {activo}, Pasivo: {pasivo}")
```

### 6.2 Bucles

```python
# For con rango
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

# For con lista
productos = ['Martillo', 'Clavo', 'Tornillo']
for producto in productos:
    print(producto)

# While
contador = 0
while contador < 5:
    print(contador)
    contador += 1
```

---

## 7. FORMATO DE SALIDA

### 7.1 f-strings (Recomendado)

```python
nombre = "Juan"
edad = 25
print(f"Hola {nombre}, tienes {edad} años")

# Con formato numérico
precio = 1234.567
print(f"Precio: ${precio:.2f}")      # $1234.57
print(f"Precio: ${precio:,.2f}")     # $1,234.57
print(f"Código: {123:05d}")          # 00123
```

### 7.2 Alineación

```python
# Izquierda, centro, derecha
nombre = "Ana"
print(f"{nombre:<10}|")  # "Ana       |"
print(f"{nombre:>10}|")  # "       Ana|"
print(f"{nombre:^10}|")  # "   Ana    |"

# Números
valor = 1500.50
print(f"{valor:>15,.2f}")  # "      1,500.50"
```

**Ejemplo de reporte:**
```python
print("=" * 50)
print(f"{'CUENTA':<15} {'DEBE':>15} {'HABER':>15}")
print("-" * 50)
print(f"{'Caja':<15} {5000:>15,.2f} {2000:>15,.2f}")
print(f"{'Bancos':<15} {10000:>15,.2f} {5000:>15,.2f}")
print("=" * 50)
```

---

## 8. FUNCIONES BUILT-IN ÚTILES

```python
# sum() - Sumar lista
numeros = [10, 20, 30]
total = sum(numeros)  # 60

# len() - Longitud
lista = [1, 2, 3, 4, 5]
cantidad = len(lista)  # 5

# sorted() - Ordenar
numeros = [3, 1, 4, 1, 5]
ordenados = sorted(numeros)  # [1, 1, 3, 4, 5]

# abs() - Valor absoluto
numero = -15
positivo = abs(numero)  # 15

# round() - Redondear
precio = 15.6789
redondeado = round(precio, 2)  # 15.68
```

---

## 9. MANEJO DE ARCHIVOS CON PANDAS

### 9.1 Importar y Leer CSV

```python
import pandas as pd

# Leer CSV
df = pd.read_csv('ventas.csv')

# Ver primeras filas
print(df.head())

# Ver información del DataFrame
print(df.info())

# Ver columnas
print(df.columns)
```

### 9.2 Operaciones Básicas

```python
# Seleccionar columna
precios = df['precio']

# Filtrar filas
mayores = df[df['precio'] > 100]

# Ordenar
df_ordenado = df.sort_values(by='precio')

# Agrupar y sumar
resumen = df.groupby('categoria')['precio'].sum()
```

### 9.3 Guardar CSV

```python
# Guardar DataFrame
df.to_csv('salida.csv', index=False)

# Con columnas específicas
df[['codigo', 'precio']].to_csv('precios.csv', index=False)
```

---

## 10. COMPARACIÓN: PANDAS vs OPEN()

### 10.1 Leer y Procesar CSV

**Con open():**
```python
total = 0
with open('ventas.csv', 'r') as archivo:
    encabezado = archivo.readline()
    for linea in archivo:
        datos = linea.strip().split(',')
        precio = float(datos[1])
        total += precio
print(f"Total: {total}")
```

**Con pandas:**
```python
import pandas as pd
df = pd.read_csv('ventas.csv')
total = df['precio'].sum()
print(f"Total: {total}")
```

### 10.2 Agrupar y Sumar

**Con open() (archivo ordenado):**
```python
cuenta_actual = None
suma_cuenta = 0

with open('datos_ordenados.csv', 'r') as archivo:
    encabezado = archivo.readline()
    for linea in archivo:
        datos = linea.strip().split(',')
        cuenta = datos[0]
        monto = float(datos[1])
        
        if cuenta_actual is None:
            cuenta_actual = cuenta
            suma_cuenta = monto
        elif cuenta != cuenta_actual:
            print(f"{cuenta_actual}: {suma_cuenta}")
            cuenta_actual = cuenta
            suma_cuenta = monto
        else:
            suma_cuenta += monto
    
    # Última cuenta
    if cuenta_actual:
        print(f"{cuenta_actual}: {suma_cuenta}")
```

**Con pandas:**
```python
import pandas as pd
df = pd.read_csv('datos.csv')
resumen = df.groupby('cuenta')['monto'].sum()
print(resumen)
```

### 10.3 Ventajas y Desventajas

| Aspecto | open() | pandas |
|---------|--------|--------|
| **Velocidad pequeños archivos** | Rápido | Más lento (overhead) |
| **Archivos grandes** | Más lento | Más rápido |
| **Memoria** | Poco uso | Alto uso |
| **Código** | Más líneas | Menos líneas |
| **Flexibilidad** | Total control | Operaciones predefinidas |
| **Curva aprendizaje** | Fácil empezar | Requiere conocer pandas |
| **Operaciones complejas** | Difícil | Fácil |

**Cuándo usar cada uno:**

**Usar open():**
- Archivos pequeños simples
- Procesamiento línea por línea
- Control total del proceso
- Poca memoria disponible
- Aprendizaje de fundamentos

**Usar pandas:**
- Análisis de datos complejos
- Múltiples operaciones (agrupar, filtrar, ordenar)
- Archivos medianos/grandes
- Prototipado rápido
- Trabajo profesional con datos

---

## 11. EJEMPLO COMPLETO: SISTEMA CONTABLE

### 11.1 Con open() - Procesar Asientos Contables

```python
# Archivo: procesar_asientos.py
from google.colab import drive
drive.mount('/content/drive')

archivo_entrada = '/content/drive/MyDrive/asientos.csv'
archivo_salida = '/content/drive/MyDrive/resumen.csv'

# Diccionario para acumular por cuenta
cuentas = {}

# Leer y procesar
with open(archivo_entrada, 'r') as archivo:
    encabezado = archivo.readline().strip().split(',')
    idx_cuenta = encabezado.index('codcta')
    idx_debe = encabezado.index('debe')
    idx_haber = encabezado.index('haber')
    
    for linea in archivo:
        datos = linea.strip().split(',')
        cuenta = datos[idx_cuenta]
        debe = float(datos[idx_debe])
        haber = float(datos[idx_haber])
        
        # Acumular en diccionario
        if cuenta not in cuentas:
            cuentas[cuenta] = {'debe': 0.0, 'haber': 0.0}
        
        cuentas[cuenta]['debe'] += debe
        cuentas[cuenta]['haber'] += haber

# Mostrar resultados
print("=" * 60)
print(f"{'CUENTA':<15} {'DEBE':>20} {'HABER':>20}")
print("-" * 60)

total_debe = 0
total_haber = 0

for cuenta in sorted(cuentas.keys()):
    debe = cuentas[cuenta]['debe']
    haber = cuentas[cuenta]['haber']
    print(f"{cuenta:<15} {debe:>20,.2f} {haber:>20,.2f}")
    total_debe += debe
    total_haber += haber

print("-" * 60)
print(f"{'TOTALES':<15} {total_debe:>20,.2f} {total_haber:>20,.2f}")
print("=" * 60)

# Guardar resumen
with open(archivo_salida, 'w') as archivo:
    archivo.write('codcta,debe,haber\n')
    for cuenta in sorted(cuentas.keys()):
        debe = cuentas[cuenta]['debe']
        haber = cuentas[cuenta]['haber']
        archivo.write(f"{cuenta},{debe},{haber}\n")

print(f"\n✓ Procesamiento completado")
print(f"✓ Cuentas procesadas: {len(cuentas)}")
```

---

## 12. EJERCICIOS PRÁCTICOS

### Ejercicio 1: Leer y Mostrar CSV
```python
# Crear archivo ventas.csv con:
# producto,cantidad,precio
# Martillo,5,15.50
# Clavo,100,0.10

# Tu código: leer y mostrar cada línea
```

### Ejercicio 2: Calcular Total
```python
# Del mismo archivo, calcular total de ventas
# total = cantidad * precio para cada producto
```

### Ejercicio 3: Agrupar Ventas
```python
# Si tienes:
# vendedor,monto
# Juan,100
# Maria,200
# Juan,150

# Calcula total por vendedor
```

### Ejercicio 4: Balance Simple
```python
# Lee archivo con debe y haber
# Calcula si hay utilidad o pérdida
```

---

## 13. ERRORES COMUNES Y SOLUCIONES

### Error 1: Archivo no encontrado
```python
# ❌ Error
with open('datos.csv', 'r') as archivo:
    ...
# FileNotFoundError

# ✓ Solución: Verificar ruta
import os
print(os.getcwd())  # Ver directorio actual
print(os.listdir())  # Ver archivos disponibles
```

### Error 2: Conversión de tipos
```python
# ❌ Error
precio = "100.50"
total = precio + 10  # TypeError

# ✓ Solución
precio = float("100.50")
total = precio + 10
```

### Error 3: División por cero
```python
# ❌ Error
promedio = suma / 0  # ZeroDivisionError

# ✓ Solución
if cantidad > 0:
    promedio = suma / cantidad
else:
    promedio = 0
```

---

## RESUMEN DE COMANDOS ESENCIALES

```python
# Archivos
with open(archivo, 'r') as f:        # Abrir lectura
with open(archivo, 'w') as f:        # Abrir escritura
archivo.readline()                    # Leer línea
archivo.read()                        # Leer todo

# Strings
texto.strip()                         # Quitar espacios
texto.split(',')                      # Separar por coma
lista.index('item')                   # Índice de elemento
','.join(lista)                       # Unir con coma

# Conversiones
int(texto)                            # String a entero
float(texto)                          # String a decimal
str(numero)                           # Número a string

# Estructuras
lista.append(item)                    # Agregar a lista
diccionario[clave] = valor           # Agregar a diccionario
for clave, valor in dict.items():    # Recorrer diccionario

# Funciones útiles
sum(lista)                            # Sumar lista
len(lista)                            # Longitud
sorted(lista)                         # Ordenar
abs(numero)                           # Valor absoluto
```

---

**Autor:** Guía para curso de Programación  
**Tema:** Procesamiento de Archivos CSV y Datos Contables  
**Nivel:** Básico-Intermedio

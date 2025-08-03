# 📐 Proyecto - Calculadora de Polinomios con Gráficas 📊

Este proyecto es una calculadora gráfica de polinomios desarrollada en Java con interfaz Swing. Permite al usuario **ingresar, operar y graficar** polinomios con validación personalizada, utilizando dos módulos principales:

- 'CalculadoraPolinomios' (interfaz gráfica y lógica de cálculo)
- 'Excepciones.ExPolinomio' (validación de entradas mediante excepciones personalizadas)

---

## 📁 Estructura del proyecto
-Proyecto poo: carpeta con el programa
-Excepciones: maneja las excepciones del programa


---

## 🛠 Instalación y ejecución

1. Abre el proyecto en **NetBeans** o cualquier otro IDE Java compatible.
2. Asegúrate de tener añadida la librería **JFreeChart** al classpath (para la parte gráfica).
3. Ejecuta el archivo 'CalculadoraPolinomios.java'.

---

## 🧮 Funcionalidades

✅ Suma de polinomios  
✅ Resta de polinomios  
✅ Multiplicación entre polinomios  
✅ Evaluación de un polinomio en un valor  
✅ Multiplicación por escalar  
✅ Graficación de uno o dos polinomios simultáneamente  
✅ Validación con excepciones personalizadas  

---

## 🧾 Consideraciones al revisar

🔹 Ingresa polinomios con el formato: 'coeficientex^exponente'  
Ejemplo válido: '2x^2 + 3x^1 + 1x^0'  
🔹 El sistema validará automáticamente el formato del polinomio.  
🔹 No se permiten exponentes o coeficientes negativos (se lanza excepción).  
🔹 Usa punto (`.`) para decimales, no coma.

---

## 🔍 Ejemplo de uso

1. **Ingresa dos polinomios válidos**  
   '3x^2 + 2x^1 + 1x^0'  
   '1x^2 + 4x^1 + 0x^0'

2. **Presiona el botón de operación** que desees (sumar, restar, multiplicar...)

3. **Presiona "Graficar"** para ver ambos polinomios en un gráfico interactivo 📈

---

## 👨‍💻 Autor

- 🧠 **Joel Angel López Ramírez**

---

## 🧩 Requisitos técnicos

- Java 8 o superior ☕  
- Librería 'JFreeChart'  
- IDE recomendado: NetBeans o IntelliJ  
- Sistema operativo: Windows, Linux o macOS

---

## 📷 Vista previa

![Ejemplo de interfaz](images/imagen.jpeg)


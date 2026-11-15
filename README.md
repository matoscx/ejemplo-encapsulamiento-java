# 🚗 Ejemplo de Encapsulamiento en Java: Implementación de la Clase Coche

> *Ejemplo práctico de Programación Orientada a Objetos (POO) en Java enfocado en la aplicación de principios de encapsulamiento y validación de datos para garantizar la integridad del estado de los objetos.*

Este proyecto demuestra cómo estructurar clases robustas en Java, utilizando atributos privados y métodos de acceso controlados para gestionar información clave como marca, modelo y precio de un vehículo.

---

## 💡 Conceptos Clave Aplicados

* **Abstracción:** Representación simplificada de un objeto del mundo real (un coche) dentro del código.
* **Encapsulamiento:** Uso estratégico de visibilidad privada en los atributos y métodos públicos (*Getters* y *Setters*) para proteger la información interna.
* **Validación de Datos:** Lógica de control interna en los métodos de asignación para evitar estados inconsistentes (como impedir la asignación de precios menores o iguales a cero).

---

## 📂 Estructura de la Clase y Métodos

* **Atributos:** `marca`, `modelo`, `precio`
* **Constructor:** Inicializa el objeto con valores predefinidos al ser instanciado.
* **Métodos de Acceso y Control:**
  * `getMarca()` / `setMarca()`
  * `getModelo()` / `setModelo()`
  * `getPrecio()` / `setPrecio()` *(incluye validación de integridad)*
* **`desplegarInformacion()`:** Método auxiliar para imprimir los detalles completos del vehículo formateados en consola.

---

## 💻 Stack Tecnológico

* **Lenguaje:** Java
* **Versión de JDK:** 8 o superior

---

## 🚀 Estructura y Uso

* **`Coche/`**: Directorio que contiene el código fuente principal de la clase y su implementación en Java.
* **Instrucciones:** Clona el repositorio, abre el archivo en tu entorno de desarrollo o IDE favorito compatible con Java (como IntelliJ, Eclipse o NetBeans), compila y ejecuta para probar el comportamiento de los métodos encapsulados.

---
*Desarrollado como práctica fundamental de los principios de la Programación Orientada a Objetos.* ✨

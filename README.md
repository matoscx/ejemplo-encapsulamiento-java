# ejemplo-encapsulamiento-java
Implementación de Clase Coche: Fundamentos de POO en Java

Este repositorio contiene un ejemplo práctico de Programación Orientada a Objetos (POO) en Java. Se centra en la creación de una clase Coche que utiliza principios de encapsulamiento para gestionar atributos como marca, modelo y precio, asegurando la integridad de los datos mediante validaciones.

El Proyecto

El objetivo de este código es demostrar cómo se estructuran las clases en Java. La clase Coche permite instanciar objetos con propiedades específicas y garantiza que el precio no sea negativo a través de un método setter con lógica de control.

Conceptos Aplicados

Abstracción: Representación de un objeto del mundo real (un coche) en código.

Encapsulamiento: Uso de atributos privados y métodos públicos (Getters y Setters) para proteger el estado del objeto.

Validación de Datos: Control de lógica interna para evitar estados inconsistentes (como precios menores a cero).

Estructura de la Clase

Atributos: marca, modelo, precio.

Constructor: Inicializa el objeto con valores definidos.

Métodos:

getMarca() / setMarca()

getModelo() / setModelo()

getPrecio() / setPrecio() (Incluye validación).

desplegarInformacion(): Imprime los detalles del vehículo en consola.

Tecnologías Utilizadas
Lenguaje: Java

JDK: 8 o superior

# 📚 Sistema de Gestión de Aprendices

El **Sistema de Gestión de Aprendices** es una aplicación básica desarrollada en **Java** que permite crear, almacenar y mostrar información de aprendices utilizando los principios de la **Programación Orientada a Objetos (POO)**.  

Este proyecto fue desarrollado con fines académicos para reforzar conceptos fundamentales como clases, objetos, encapsulamiento, validación de datos y uso de colecciones dinámicas.

---

## 🎯 Objetivo del Proyecto

El objetivo principal es fortalecer conocimientos en:

- Creación de clases y objetos  
- Encapsulamiento mediante atributos privados  
- Uso de constructores  
- Métodos getters y setters  
- Validación básica de datos  
- Uso de estructuras dinámicas como `ArrayList`  

---

## ⚙️ Funcionamiento General

El programa inicia en la clase principal `App`, donde se crean varios objetos de tipo `Aprendiz`.

Cada aprendiz contiene información básica como:

- Nombre  
- Documento  
- Correo  
- Edad  

Los objetos creados se almacenan en una lista dinámica (`ArrayList`). Posteriormente, el programa recorre la lista utilizando un ciclo `for-each` e imprime en consola la información de cada aprendiz.

El sistema incluye validaciones básicas para garantizar que:

- El correo contenga el símbolo "@"
- La edad esté dentro de un rango válido

Si los datos no cumplen estas condiciones, el programa genera una excepción.

---

## 🏗️ Estructura del Proyecto


com.sena
│
├── Aprendiz.java
└── App.java


- **Aprendiz.java**: Define los atributos y comportamientos del aprendiz.
- **App.java**: Contiene el método `main`, donde se ejecuta el programa.

---

## 💻 Ejecución del Programa

1. Compilar los archivos:


javac com/sena/*.java


2. Ejecutar la aplicación:


java com.sena.App


Al ejecutarse, el sistema mostrará en consola la información de los aprendices registrados.

---

## 🛠️ Tecnologías Utilizadas

- Java  
- Programación Orientada a Objetos (POO)  
- Colecciones (`ArrayList`)  
- Manejo básico de excepciones  

---

## 📌 Estado del Proyecto

Proyecto académico funcional desarrollado para practicar los fundamentos de Java.

---

## 👨‍💻 Autor

Jonathan Andres Jimenez Aguilera - 3311976.
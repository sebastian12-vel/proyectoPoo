# 🎬 Proyecto POO: Sistema de Gestión de Contenidos Audiovisuales

## 📘 Introducción
El presente proyecto tiene como propósito aplicar los principios fundamentales de la **Programación Orientada a Objetos (POO)** mediante el desarrollo de un sistema que gestiona distintos tipos de contenidos audiovisuales, tales como películas, series, documentales, cortometrajes y videos educativos.

A través de la creación de clases, subclases y relaciones entre ellas (asociación, agregación y composición), se busca modelar una estructura realista del mundo audiovisual, mostrando cómo los diferentes elementos —actores, investigadores, temporadas, entre otros— interactúan dentro del sistema.

Este proyecto permite comprender la importancia del **diseño modular, la reutilización de código y la jerarquía de clases**, reforzando las bases de la POO en un contexto práctico y cercano al ámbito del entretenimiento y la gestión multimedia.

---

## 🎯 Objetivos

### Objetivo General
Desarrollar un sistema orientado a objetos en Java que modele la gestión de contenidos audiovisuales, aplicando correctamente los conceptos de **herencia, encapsulamiento, composición, agregación y asociación** entre clases.

### Objetivos Específicos
1. Diseñar e implementar una estructura de clases que represente diferentes tipos de contenido audiovisual (películas, series, documentales, etc.).
2. Incorporar nuevas clases relacionadas (Actor, Temporada e Investigador) y establecer las relaciones apropiadas entre ellas.
3. Crear subclases adicionales (como Cortometraje y VideoEducativo) que amplíen la funcionalidad del sistema.
4. Implementar métodos que permitan la creación, manipulación y visualización de los objetos definidos.
5. Elaborar un diagrama de clases que refleje la jerarquía y relaciones entre las clases del proyecto.
6. Validar el correcto funcionamiento del sistema mediante pruebas en la clase `Main.java`.
7. Documentar el proyecto y publicarlo en un repositorio de GitHub.

---

## 🧩 Descripción de las Clases

### **Clase Base**
- **ContenidoAudiovisual**  
  Clase principal de la que heredan las demás. Contiene atributos comunes como `id`, `titulo`, `duracionEnMinutos` y `genero`.  
  Incluye el método `mostrarDetalles()` para mostrar información general.

---

### **Subclases Principales**
- **Pelicula**: Hereda de `ContenidoAudiovisual` y añade el atributo `estudio`.  
- **SerieDeTV**: Hereda de `ContenidoAudiovisual` e incluye el atributo `temporadas`.  
- **Documental**: Hereda de `ContenidoAudiovisual` y tiene un atributo `tema`.  

---

### **Clases Asociadas**
- **Actor**: Asociada a `Pelicula` (asociación). Representa a los actores que participan en una película.  
- **Temporada**: Asociada a `SerieDeTV` (agregación). Representa una temporada dentro de una serie.  
- **Investigador**: Asociada a `Documental` (composición). Representa al investigador vinculado a un documental.

---

### **Subclases Adicionales**
- **Cortometraje**: Hereda de `ContenidoAudiovisual`. Incluye atributos como `director` y `premiado`.  
- **VideoEducativo**: Hereda de `ContenidoAudiovisual`. Contiene información como `tema`, `autor` y `nivel`.

---

## ⚙️ Instrucciones de Ejecución

1. Clonar el repositorio desde GitHub:
   ```bash
   git clone https://github.com/tuusuario/poo-contenido-audiovisual.git

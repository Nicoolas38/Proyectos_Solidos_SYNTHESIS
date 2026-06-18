# Detector de Sólidos Geométricos con Inteligencia Artificial

---

## Descripción General

Detector de Sólidos Geométricos es una aplicación desarrollada con tecnologías modernas de visión por computador e inteligencia artificial, diseñada para identificar, clasificar y analizar sólidos geométricos a partir de imágenes capturadas en tiempo real o seleccionadas desde el dispositivo. El objetivo principal de esta herramienta es facilitar el aprendizaje de la geometría espacial mediante una experiencia interactiva, intuitiva y apoyada por algoritmos de reconocimiento visual.

La aplicación está orientada a estudiantes, docentes, instituciones educativas y cualquier persona interesada en comprender mejor las características de los cuerpos geométricos tridimensionales. Gracias a su sistema de análisis automático, el usuario puede apuntar la cámara hacia un objeto físico o una representación gráfica y obtener información detallada sobre su clasificación geométrica, propiedades matemáticas y aplicaciones prácticas.

---

## Objetivo del Proyecto

El propósito de este proyecto es combinar conceptos de matemáticas, inteligencia artificial y desarrollo de software para crear una herramienta educativa capaz de reconocer sólidos geométricos de manera automática. La aplicación busca transformar el aprendizaje tradicional en una experiencia más dinámica, permitiendo a los usuarios interactuar con modelos geométricos y recibir retroalimentación inmediata.

Además, el proyecto demuestra la aplicación práctica de técnicas de procesamiento de imágenes y aprendizaje automático en problemas educativos, contribuyendo al desarrollo de soluciones tecnológicas innovadoras para la enseñanza de las ciencias exactas.

---

## Principales Características

### Reconocimiento Automático de Figuras

La aplicación es capaz de identificar diferentes sólidos geométricos mediante algoritmos de visión artificial. Entre los sólidos reconocidos se encuentran el cubo, prisma rectangular, prisma triangular, cilindro, cono, esfera, pirámide cuadrangular, pirámide triangular, tetraedro, octaedro, dodecaedro e icosaedro.

El sistema analiza la imagen utilizando técnicas de detección de bordes, extracción de características y modelos de clasificación entrenados previamente para determinar la figura observada.

---

### Información Matemática Detallada

Una vez identificado el sólido geométrico, la aplicación proporciona información educativa relevante, incluyendo:

- Nombre de la figura.
- Número de caras.
- Número de vértices.
- Número de aristas.
- Fórmulas de área superficial.
- Fórmulas de volumen.
- Desarrollo plano de la figura.
- Propiedades geométricas especiales.
- Ejemplos de objetos reales que poseen dicha forma.

Esta funcionalidad convierte a la aplicación en una herramienta de aprendizaje completa para estudiantes de primaria, secundaria y educación superior.

---

### Escaneo en Tiempo Real

La aplicación incorpora un sistema de análisis en vivo mediante la cámara del dispositivo. Gracias a esta característica, el usuario puede apuntar la cámara hacia una figura física y recibir resultados instantáneos sobre la clasificación del sólido.

El procesamiento se realiza de manera eficiente para ofrecer una experiencia fluida y precisa incluso en dispositivos móviles con recursos limitados.

---

### Interfaz Intuitiva

La interfaz ha sido diseñada siguiendo principios modernos de experiencia de usuario para garantizar una navegación sencilla y accesible. Los menús son claros, la información se presenta de manera organizada y los resultados pueden visualizarse fácilmente mediante gráficos, ilustraciones y modelos tridimensionales.

---

### Base de Datos Educativa

La aplicación incluye una base de datos interna con información detallada sobre cada sólido geométrico. Esto permite que los usuarios consulten conceptos teóricos, ejemplos prácticos y ejercicios relacionados con cada figura identificada.

Además, la base de datos puede actualizarse para incorporar nuevos contenidos educativos y mejorar continuamente la experiencia de aprendizaje.

---

## Arquitectura del Sistema

El proyecto está estructurado bajo una arquitectura modular que facilita el mantenimiento, la escalabilidad y la incorporación de nuevas funcionalidades.

### Módulo de Captura de Imágenes

Responsable de obtener imágenes desde la cámara del dispositivo o desde archivos almacenados localmente.

### Módulo de Procesamiento

Encargado de realizar operaciones como:

- Conversión de imágenes.
- Filtrado de ruido.
- Detección de contornos.
- Segmentación de objetos.
- Extracción de características geométricas.

### Módulo de Inteligencia Artificial

Implementa modelos de aprendizaje automático y visión por computador para la clasificación de los sólidos geométricos detectados.

### Módulo de Base de Datos

Gestiona toda la información relacionada con las figuras geométricas, propiedades matemáticas y registros de detecciones realizadas por los usuarios.

### Módulo de Presentación

Se encarga de mostrar los resultados obtenidos de forma clara y visualmente atractiva.

---

## Tecnologías Utilizadas

El desarrollo del proyecto integra diversas tecnologías modernas, entre ellas:

- Python
- Java
- Kotlin
- TensorFlow
- OpenCV
- SQLite
- Firebase
- Android Studio
- FastAPI
- HTML5
- CSS3
- JavaScript

Estas herramientas permiten construir una solución robusta, eficiente y adaptable a diferentes entornos de ejecución.

---

## Funcionamiento de la Aplicación

El funcionamiento del sistema se basa en una serie de etapas que permiten identificar correctamente un sólido geométrico.

En primer lugar, el usuario captura una imagen utilizando la cámara del dispositivo o selecciona una fotografía almacenada previamente. Posteriormente, el sistema procesa la imagen eliminando ruido y mejorando la calidad visual para facilitar el reconocimiento.

Una vez procesada la imagen, los algoritmos de visión artificial analizan las formas presentes y extraen características relevantes como bordes, esquinas, proporciones y patrones geométricos. Estas características son enviadas al modelo de inteligencia artificial, el cual compara los datos obtenidos con los patrones previamente aprendidos durante el entrenamiento.

Finalmente, la aplicación muestra el sólido identificado junto con información matemática detallada, permitiendo al usuario comprender mejor las propiedades de la figura detectada.

---

## Aplicaciones Educativas

El sistema tiene múltiples usos dentro del ámbito académico:

- Apoyo a clases de geometría.
- Actividades de aprendizaje interactivo.
- Evaluaciones prácticas.
- Laboratorios virtuales.
- Proyectos de ciencias y matemáticas.
- Desarrollo de competencias tecnológicas.
- Introducción a la inteligencia artificial aplicada a la educación.

La herramienta permite que los estudiantes visualicen conceptos abstractos de una forma más concreta y cercana a la realidad, favoreciendo la comprensión de temas relacionados con la geometría espacial.

---

## Beneficios del Proyecto

### Para Estudiantes

- Aprendizaje visual e interactivo.
- Comprensión más rápida de conceptos geométricos.
- Retroalimentación inmediata.
- Mayor motivación por el estudio de las matemáticas.
- Desarrollo de habilidades tecnológicas.

### Para Docentes

- Herramienta de apoyo pedagógico.
- Recursos didácticos innovadores.
- Facilita la explicación de conceptos abstractos.
- Posibilidad de integrar tecnología en el aula.
- Mayor participación estudiantil.

### Para Instituciones Educativas

- Promueve la transformación digital.
- Fomenta la enseñanza basada en tecnología.
- Incentiva proyectos interdisciplinarios entre matemáticas e informática.
- Favorece la innovación educativa.

---

## Impacto Tecnológico

Este proyecto demuestra cómo la inteligencia artificial puede ser utilizada para resolver problemas educativos reales. La combinación de visión por computador, aprendizaje automático y dispositivos móviles permite crear experiencias de aprendizaje modernas que mejoran significativamente la interacción entre el estudiante y el conocimiento.

Asimismo, el sistema constituye un ejemplo práctico de aplicación de tecnologías emergentes en el ámbito académico, sirviendo como referencia para futuros desarrollos relacionados con educación inteligente, análisis visual y automatización de procesos de enseñanza.

---

## Futuras Mejoras

Las futuras versiones del proyecto podrían incluir:

- Reconocimiento de figuras geométricas complejas.
- Realidad aumentada para visualizar modelos tridimensionales.
- Generación automática de ejercicios matemáticos.
- Estadísticas de aprendizaje personalizadas.
- Integración con plataformas educativas.
- Soporte multilenguaje.
- Reconocimiento mediante video en tiempo real.
- Modelos de inteligencia artificial más avanzados.
- Compatibilidad con dispositivos de realidad virtual.
- Exportación de reportes académicos.

Estas mejoras permitirán ampliar las capacidades del sistema y ofrecer una experiencia educativa aún más completa.

---

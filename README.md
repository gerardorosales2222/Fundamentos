![Static Badge](https://img.shields.io/badge/Fundamentos%20De%20Programación-I.C.S.%206030-brightgreen)

# Material de la Materia FUNDAMENTOS DE PROGRAMACIÓN
###### Profesor Gerardo Rosales
---

¡Bienvenidos al repositorio central de la materia! Este espacio está diseñado para acompañarlos en sus primeros pasos en el mundo del desarrollo de software. Aquí encontrarán el material teórico básico, guías de buenas prácticas y los accesos a los desafíos prácticos de cada unidad.

---

## Conceptos Fundamentales

### 1. ¿Qué es un Algoritmo?
Un algoritmo es un conjunto de pasos ordenados, finitos y precisos para resolver un problema o cumplir un objetivo. 

Una característica crucial de los algoritmos es que son **secuenciales**. Esto significa que el orden de las instrucciones es estrictamente vinculante: **si se cambia el orden de los pasos, el resultado final no será el mismo** o el programa simplemente no funcionará. Al igual que en una receta de cocina, no podemos hornear la masa antes de mezclar los ingredientes.

### 2. El Ciclo de la Información: Entrada ➡️ Proceso ➡️ Salida
Cualquier sistema informático o programa basa su funcionamiento en este flujo continuo de información:

![Ciclo de la Información](./Actividad01/01%20Info.jpg)

**Entrada (Input):** Son todos los datos que el programa necesita recibir para poder trabajar. Pueden provenir de un teclado, un sensor, un archivo o una base de datos.
**Proceso:** Es la lógica del programa. Aquí se realizan los cálculos, operaciones matemáticas, comparaciones y manipulación de los datos de entrada según las reglas que hayamos definido.
**Salida (Output):** Es el resultado obtenido tras procesar los datos. Puede ser un mensaje en la pantalla, un archivo generado, un gráfico o la activación de un componente físico.

## 3. 🛠️ Herramientas de Representación

Antes de escribir código en un lenguaje de programación real, utilizamos herramientas abstractas para diseñar y entender la lógica de nuestras soluciones:

### A. Diagrama de Flujo
Es la **representación gráfica** de un algoritmo. Utiliza símbolos geométricos estandarizados (rectángulos, rombos, óvalos) conectados mediante flechas (líneas de flujo) para indicar la secuencia de ejecución. Es ideal para visualizar el camino que siguen los datos y las decisiones lógicas de manera visual.

### B. Pseudocódigo
Es la **representación narrativa** de un algoritmo. Utiliza una mezcla de lenguaje humano (español) con algunas estructuras y palabras clave propias de la programación (como `Inicio`, `Fin`, `Si... Entonces`, `Leer`, `Escribir`). Nos permite concentrarnos exclusivamente en la lógica del problema sin preocuparnos todavía por la sintaxis estricta de una computadora.

Un pseudocódigo formal sigue un estándar de **palabras clave reservadas** (como `Inicio`, `Fin`, `Definir`, `Leer`, `Escribir`, `Si-Entonces-Sino`, `Mientras`) y reglas de **identación (sangría)**. Esto permite describir la lógica de un programa con absoluta precisión técnica, abstracción de datos y control de flujo, sin que el desarrollador deba preocuparse todavía por las restricciones sintácticas o la compilación de un lenguaje de programación específico.

Es un **lenguaje de especificación de algoritmos** de alto nivel que utiliza una estructura sintáctica fuertemente inspirada en los lenguajes de programación reales, pero adaptada al idioma humano (español).


### 4. Abstracción y Tipos de Datos: Del Pseudocódigo a la Memoria
Para que un algoritmo pueda procesar información, necesita almacenar los datos de entrada y los resultados parciales en contenedores dinámicos llamados **variables**. Sin embargo, la computadora necesita saber de antemano qué tipo de información va a guardar en cada contenedor para organizar su memoria RAM.

Cuando trabajamos en **Pseudocódigo**, utilizamos una abstracción de alto nivel (más cercana al pensamiento humano) para clasificar los datos de forma general:

* **Entero:** Para números sin componentes decimales (ej. cantidad de alumnos, años).
* **Real:** Para cualquier número que requiera precisión decimal o fraccionaria (ej. promedios, precios, temperaturas).
* **Caracter / Cadena:** Para texto, letras o frases.
* **Logico:** Para valores de verdad (Verdadero / Falsos).

#### La Transición a un Lenguaje de Programación Real (C++)
Cuando migramos del diseño en pseudocódigo hacia un entorno de desarrollo real, el concepto abstracto de "Tipo de Dato" se materializa en la sintaxis del lenguaje. El sistema operativo y el procesador requieren conocer la precisión exacta del dato para asignarle un espacio físico (en bytes) dentro de la memoria.

Por ejemplo, aquel tipo de dato que en nuestro pseudocódigo llamamos **`Real`**, en lenguajes como C++ se divide en opciones específicas según su capacidad de almacenamiento:

* **`float` (Punto Flotante):** Almacena números decimales utilizando un espacio estándar de memoria (4 bytes). Es útil para operaciones cotidianas que no requieran una precisión quirúrgica extrema.
* **`double` (Precisión Doble):** Almacena números decimales utilizando el doble de espacio en memoria (8 bytes). Ofrece una precisión matemática muchísimo mayor y es el estándar moderno en la industria para la mayoría de los cálculos numéricos.

> 📝 **Nota Importante de la Cátedra (El Bosque vs. El Árbol):**
> En esta etapa de su formación, es natural sentir curiosidad o confusión ante la variedad de tipos de datos técnicos como `float` o `double`. Sin embargo, es fundamental comprender que **el valor de un programador no radica en la memorización de la precisión exacta de un tipo de dato, sino en su capacidad para razonar y modelar una solución lógica.**
> 
> Una elección técnica menor entre un flotante o un doble es un detalle de implementación secundario. El verdadero núcleo del desarrollo de software es entender el flujo de la información, estructurar un algoritmo eficiente y resolver el problema planteado. Enfóquense en construir la lógica; la sintaxis y los tipos nativos del lenguaje se adoptarán de manera natural con la práctica.

---


---

## Práctica y Actividades

La mejor forma de aprender a programar es resolviendo problemas y entrenando la lógica. A continuación, se encuentra el acceso a la primera guía práctica de la materia:

* 👉 **[Acceder a la Actividad 01](./Actividad01/README.md)**: En este apartado encontrarán los primeros ejercicios para ejercitar el pensamiento algorítmico, identificar Entradas/Procesos/Salidas y diseñar sus primeros pseudocódigos y diagramas de flujo.
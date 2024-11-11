Debido a la previa experiencia del equipo en Cypress con la implementación de monkeys, su uso fue más sencillo. Enfocarlo a pruebas E2E desde cero fue un proceso de análisis y ayuda de los tutores para encontrar la mejor forma de organizar el código donde evidenciamos las fortalezas y debilidades
## Puntos a favor de la experiencia de uso de Cypress 
* **Interfaz de debug visual:** Se ofrece una interfaz gráfica para ver las pruebas en tiempo real y además se puede interactuar con ella, lo que facilita el debugging y el análisis de los selectores en la aplicación. 

* **Manejo de la asincronía:** El core de Cypress es que los comandos no retornan los objetos si no que los proporciona y mantiene, esto hace que los comandos sean asincrónicos, lo que permite codificar más rápido sin preocuparse de las esperas explicitas. 

* **Informes detallados:** Cypress junto con el video y la ejecución en interfaz gráfica, permite obtener un informe detallado de la ejecución de las pruebas, con el cual se pueden tomar decisiones sobre la aplicación como errores o puntos de mejora necesarios. 

* **Sintaxis clara:** La sintaxis en Cypress es concisa y clara, permitiendo entender el código sin mucho esfuerzo, siendo un punto fuerte para la documentación y reduce la curva de aprendizaje. 

* **Documentación:** Al ser una de las herramientas mas usadas, tiene una documentación muy detallada, lo que permite buscar funcionalidades más extensas en su [repositorio](https://docs.cypress.io/api/table-of-contents) y esto ayudo a realizar con mayor facilidad las pruebas E2E

## Puntos en contra de la experiencia de uso de Cypress
* **Nativamente no es compatible con el patrón Given-Then-When:** Cypress permite realizar configuraciones para trabajar con el patrón de Cucumber, sin embargo, no hay una integración nativa para BBD, esto ocasiona que se deba realizar un análisis de la organización del código y la modularidad de este, para obtener una ejecución más natural del patrón mencionado. 

* **No ejecuta en múltiples pestañas las pruebas:** Solo permite trabajar con una pestaña y una ejecución secuencial de las pruebas, evitando pruebas en paralelo o comunicación entre ejecución de pruebas. 

* **Pruebas en aplicaciones de dispositivos móviles:** Aunque no lo trabajamos en el proyecto, es importante mencionar que una gran desventaja es que no puede ejecutar de forma nativa pruebas para aplicaciones móviles. Esta es una limitación significativa, especialmente considerando el crecimiento constante en el desarrollo de aplicaciones móviles, donde otras herramientas pueden ser más adecuadas para cubrir estos casos. 

* **Demora en la generación de datos aleatorios o completando algunas pruebas**: Aunque Cypress nos parece muy práctico y útil en la creación y la ejecución de pruebas e2e, notamos que tenía un ligero atraso realizando la prueba y en pasos como escribir datos aleatorios se veía que el programa se tomaba mucho tiempo, así como ejecutando algunos pasos de click y selección.

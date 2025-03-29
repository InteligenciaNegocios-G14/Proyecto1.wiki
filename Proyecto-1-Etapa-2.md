Miembros del grupo

Mateo Rincon- 202221402

Nicolas Arango- 202220342

Amalia Carbonell- 202122079


### Etapa 1 : Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API

Los resultados de esta etapa se pueden encontrar en el codigo y explicados detalladamente en el documento ( LINK DE DOCUMENTO) 

### Etapa 2: Desarrollo de la aplicación y justificación.

- Rol de la organización: La organización tiene una tarea extremadamente delicada y esto es entrenar el modelo. Entrenar el modelo en si no es difícil, sencillamente corresponde entregar un archivo y automáticamente se hará el reentrenamiento. Donde recae la criticidad de la tarea es que la organización debe cerciorarse de que los datos con los que están entrenando el modelo son datos valiosos y bien clasificados. Esto hará que el modelo sea cada vez más robusto pero si la organización entrena el modelo con datos mal clasificados puede llevar a que el modelo clasifique noticias futuras con un menor porcentaje de veracidad, generando un modelo que no aporte mucho al objetivo que es identificar las noticias falsas

- Desarrollo de la aplicación: Se puede evidenciar en el código. Adicionalmente se explica el proceso y producto en el documento (LINK DOCUMENTO) 
- Preguntas: 
**¿Qué recursos informáticos requiere para entrenar, ejecutar, persistir el modelo analítico y desplegar la aplicación? **
Se requiere una base de datos robusta para almacenar noticias verificadas, capacidad de cómputo para entrenar el modelo y servidores para ejecutar y desplegar la aplicación.
**¿Cómo se integrará la aplicación construida a la organización, estará conectada con algún proceso del negocio o cómo se pondrá a disposición del usuario final? **

**¿Qué riesgos tiene para el usuario final usar la aplicación construida?**
Posibles falsos positivos o negativos en la clasificación de noticias, dependencia excesiva de la herramienta sin pensamiento crítico y riesgo de manipulación del modelo si la base de datos no se gestiona adecuadamente.
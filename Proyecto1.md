Miembros del grupo 

Mateo Rincon- 202221402

Nicolas Arango- 202220342

Amalia Carbonell- 202122079


## **Seccion 1- Documentación del proceso de aprendizaje automático.**
El documento que contiene el [Modelo Canva](https://github.com/InteligenciaNegocios-G14/Proyecto1/blob/main/Machine%20Learning%20Canvas%20(v1.2).docx) se encuentra en el proyecto de GitHub. 

## **Seccion 2- Entendimiento y preparación de los datos (a nivel de código y análisis).**
Esta parte del proyecto se encuentra en el Jupiter Notebook [proyecto1](https://github.com/InteligenciaNegocios-G14/Proyecto1/blob/main/Proyeto1.ipynb). En este documento se realiza todo el entendimiento y preparación de los datos. 

## **Seccion 3 - Modelado y evaluación**
La aplicación de diferentes algoritmos de clasificación se realiza en el mismo notebook mencionado anteriormente: [proyecto1](https://github.com/InteligenciaNegocios-G14/Proyecto1/blob/main/Proyeto1.ipynb). En este archivo se presentan las métricas de resultados para cada unos de los algoritmos. 

## **Seccion 4 - Resultados** 
Los resultados de cada uno de los algoritmos se encuentra en el mismo notebook, después de la ejecución de cada respectivo algoritmo. [proyecto1](https://github.com/InteligenciaNegocios-G14/Proyecto1/blob/main/Proyeto1.ipynb). Adicionalmente, para el análisis de palabras seleccionadas para identificar noticias falsas, se realizo un análisis de las palabras mas importantes en las noticias. Se utilizo el siguiente proceso 


(Obtener las palabras del vectorizador TF-IDF)
feature_names = tfidf.get_feature_names_out()

(Obtener la importancia de cada palabra en el árbol de decisión)
importances = arbol.feature_importances_

(Crear un DataFrame para visualizar los resultados)
word_importance = pd.DataFrame({'Palabra': feature_names, 'Importancia': importances})

(Ordenar de mayor a menor importancia)
word_importance = word_importance.sort_values(by='Importancia', ascending=False)

(Mostrar las 10 palabras más importantes) 
print(word_importance.head(10))
Este codigo dio como resultado los siguientes valores

Palabra	Importancia

equo	-12.840344

eajpnv	-11.138856

bng	-10.974469

podemos	10.200223

vers	-8.231349

erc	8.004956

sánchez	7.732679

canaria	-7.706493

narbona	-7.579319

calviño	-6.873507

prieto	-6.525604

canarias	-6.389590

gallardo	-6.388974

per	-6.286814

boluarte	-6.256526

pnc	-6.024917

compromís	5.578727

iu	5.256637

cura	-5.252350

david	-5.233566

Estas son las 20 palabras mas relevantes, tanto para las noticias falsas como para las noticias verdaderas. Si el valor es negativo muestra la importancia de la palabra en las noticias negativas y si la importancia es positiva muestra la importancia en las noticias positivas. 

Los datos de prueba compartidos se encuentran en el siguiente archivo de [predicciones](https://github.com/InteligenciaNegocios-G14/Proyecto1/blob/main/predicciones.csv)
Adicionalmente, se tiene un video en el cual se explica el proyecto y los resultados, se puede ver a través de este link https://youtu.be/vSdYXY7H6Ic

## **Sección 5. Trabajo en equipo**
### Reparticion de puntos: Los 100 puntos se repartieron de la siguiente manera 

Mateo Rincon - 33.3

Nicolas Arango - 33.3

Amalia Carbonell - 33.3 

### Roles 
Amalia: Líder de proyecto--> Está a cargo de la gestión del proyecto. Definió las fechas de reuniones, pre-entregables del grupo y verifica las asignaciones de tareas para que la carga sea equitativa y se cubra la totalidad de los entregables. Se encarga de subir la entrega del grupo. Se encargo de la wiki. 

Nicolas: Líder de datos--> Se encarga de gestionar los datos que se van a usar en el proyecto y de las asignaciones de tareas sobre datos. Debe dejarlos disponibles para todo el grupo y garantizar la entrega en el repositorio de git. Realizo la n gramas y vectorización. 

Mateo: Líder de analítica--> Se encarga de gestionar las tareas de analítica del grupo. Se encarga de verificar que los entregables cumplen con los estándares de análisis y que se tiene el “mejor modelo” según las restricciones existentes. Realizo la vectorización. 

### Tareas realizadas

Mateo: 
- Acompañamiento con el análisis de resultados, decisión del modelo definitivo, csv de resultados finales, implementación algoritmo y vectorización. 

Nicolas: 
- Carga de datos, procesamiento de texto,( n gramas y vectorización), preparación de datos previos a algoritmos de cada uno de los miembros del grupo, verificación de entregables. 

Amalia
- Coordinación de fechas, reuniones, deadlines intermedios, avances de grupo, gestion interna, modelo canva, wiki, limpieza de datos, implementación algoritmo. 

### Tiempo por tareas 
Los tiempo se muestran sumados entre todos los integrantes del grupo. 

Seccion 1: 2 horas

Seccion 2: 6 horas

Seccion 3: 10 horas 

Seccion 4: 2 horas 

### Algoritmos de clasificación 
- Regresion Logaritmica: Amalia 
- Arboles de decision : Mateo 
- Máquina de Vectores de Soporte: Nicolas 

### Retos enfrentados 
- TD IDF: se presentaron problemas al implementar y entender el TD IDF
- Variables: como todos utilizamos las mismas variables, cuando se integraron los códigos nos encontramos con problemas sin sentido al intentar utilizar los valores de x o x_tdidf asignados al inicio del proyecto. 

### Puntos a mejorar para la siguiente entrega 
- Mejor comunicación 
- Creación de ramas para evitar conflictos en codigo que atrasen el proceso 
- Mejor manejo del tiempo de la entrega 

### Uso chat GPT 
- compresion TD IDF, vectorizacion, errores de x_tdidf, compresión de formulas.  



# 🍷 Nuestra historia de datos · Calidad del vino

## 1. 🎯 Pregunta principal

- **¿Qué características fisicoquímicas se asocian más con la puntuación sensorial del vino?:** El alcohol mostró la asociación positiva más fuerte (+0,44). La densidad (−0,31) y la acidez volátil (−0,27) mostraron las asociaciones negativas más marcadas.


- **¿Qué diferencias observamos entre las muestras de tinto y blanco?:** En esta muestra, los blancos obtuvieron una puntuación media algo mayor (5,88 frente a 5,64) y presentaron más azúcar residual en promedio (6,39 frente a 2,54 g/L). Son dos diferencias observadas en los datos. El análisis no permite atribuir la diferencia de puntuación al azúcar.

## 2. 🔍 Metodología

Unimos **6.497 muestras** del dataset Wine Quality, 1.599 tintas y 4.898 blancas. Añadimos `wine_type` para identificar el tipo de vino y usamos `quality` como puntuación sensorial.

Agrupamos los datos por `wine_type` y resumimos el alcohol, el pH, el azúcar residual y la calidad con la media, la mediana, la desviación estándar, el mínimo y el máximo. También seleccionamos las cinco graduaciones más altas y las cinco más bajas de cada tipo para revisar casos extremos. Por último, calculamos las correlaciones entre la puntuación y las 11 medidas fisicoquímicas en el conjunto completo.

## 3. 📌 Hallazgo principal

**El alcohol fue la variable con mayor correlación lineal con la puntuación sensorial (`r = +0,44`).** En esta muestra, los vinos con mayor graduación tendieron a recibir puntuaciones más altas. La densidad (`r = −0,31`) y la acidez volátil (`r = −0,27`) mostraron las asociaciones negativas más marcadas con la puntuación.

## 4. 📊 Visualización

![alt text](image.png)

Para leerlo, nos fijamos en los cruces de `quality` con `alcohol`, `density` y `volatile acidity`. El signo indica la dirección de la relación. Cuanto más lejos está el valor de cero, más intensa es la asociación lineal.

En el mapa de calor nos fijamos en la fila de calidad. El alcohol tiene la asociación más fuerte (+0,44): los vinos con más graduación tendieron a recibir mejores notas. La densidad y la acidez volátil muestran la tendencia contraria. El gráfico muestra asociaciones, no causas.

## 5. 💡 Tres conclusiones

1. **El alcohol presentó la asociación lineal más marcada con la puntuación** entre las 11 medidas analizadas.
2. **Una graduación alta puede aparecer con puntuaciones distintas.** El tinto con mayor graduación, **14,9 % vol.**, recibió un **5**. Otro tinto de **14,0 % vol.** recibió un **8**.
3. **La puntuación media fue algo mayor en los blancos de esta muestra.** Los blancos promediaron **5,88** y los tintos **5,64**, una diferencia de **0,24 puntos**.

## 6. ⚠️ Limitaciones

El mapa de calor reúne tintos y blancos. Para saber si la asociación entre alcohol y puntuación se mantiene dentro de cada tipo, tendríamos que calcular las correlaciones por separado. El análisis es observacional, así que **no podemos afirmar que aumentar el alcohol mejore la puntuación**.

Detectamos **1.177 filas idénticas adicionales**. Sin un identificador de botella o lote, no podemos saber si corresponden a registros repetidos o a muestras distintas con las mismas mediciones. Para extender las conclusiones, harían falta datos de otras regiones y estilos de vino, así como información sobre la variedad de uva y el proceso de elaboración.
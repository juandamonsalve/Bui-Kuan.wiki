### Errores
La implementación del proyecto Bui-Kuan se desarrolló como un proceso de mejora, pero lleno de retos y aprendizaje, trazando un camino marcado por errores prácticos y teóricos.

En la fase de desarrollo del proyecto Bui-Kuan, nos enfrentamos a desafíos prácticos, especialmente en la programación, debido a nuestra limitada experiencia en este campo. Al utilizar el sensor MAX30102 para medir la frecuencia cardiaca en un muñeco, nos enfrentamos al problema de conseguir que la acción cardiaca normal se reprodujera en circunstancias no dinámicas. Este fenómeno fue acreditado a la reflexión de la luz, que requirió  un proceso de depuración para aislar y mejorar la precisión de la detección del flujo sanguíneo y así obtener mediciones más coherentes en objetos inanimados. Este problema demuestra la importancia de ajustar y mejorar continuamente los cálculos y algoritmos para garantizar que se produzcan resultados exactos y fiables, incluso en condiciones de uso específicas. 

Por otra parte, al evaluar la saturación del oxígeno (SpO2), observamos valores desviados, lo que plantea interrogantes sobre la calibración y la traducción de la información en determinados entornos. El sensor de sonido presentaba complicaciones al discriminar la comunicación con la respiración, lo que generaba información contradictoria y ponía en duda la determinación de su correcto funcionamiento.

Además, nosotros enfrentamos desafíos específicos en la fase de impresión del prototipo. La complejidad se presentó en forma de dificultades de adherencia, donde la correcta fijación de las capas del modelo a menudo se veía comprometida. Esta situación generó la necesidad de abordar ajustes adicionales después de cada intento de impresión, alargando significativamente los plazos de producción y presentando un desafío adicional en el proceso de construcción del prototipo. La integración de códigos inicialmente concebidos para la plataforma Arduino en el microcontrolador ESP32 planteó desafíos significativos en la recepción de señales, manifestándose como un inconveniente crucial durante la fase de implementación del proyecto Bui-Kuan. 
La transición entre estas plataformas no sólo suscitó problemas de compatibilidad, sino que también impactó la funcionalidad del ESP32, resultando en la pérdida de capacidad para recibir señales de manera efectiva. Este escenario nos condujo a buscar asesoramiento especializado, donde un tutor con conocimientos específicos tuvo que intervenir para reiniciar el microcontrolador desde cero.

En el ámbito teórico, nos encontramos con desafíos relacionados con la aplicación de la ley de Kirchhoff en el sensor de temperatura, donde la necesidad de conexiones adicionales con resistencias no estaba inicialmente clara. Asimismo, se cometió el error de aplicar una fuente de 5 voltios a la pantalla LED y al sensor de sonido, diseñados para operar a 3.3 voltios, resultando en un riesgo de daño para estos componentes. Estos errores resaltan la importancia de la comprensión detallada de las especificaciones técnicas de los dispositivos utilizados y la necesidad de una cuidadosa planificación eléctrica para evitar situaciones de sobrevoltaje que podrían comprometer la integridad de los componentes electrónicos
.
Para finalizar, se puede establecer una relación entre estos errores y los principios de la lógica clásica. Los problemas de ambigüedad en la interpretación de señales de sonido como respiraciones y la violación de la identidad en la integración de códigos de Arduino en la plataforma ESP32 reflejan la importancia de aplicar rigurosamente los principios lógicos en el diseño y desarrollo de sistemas. Además, la situación donde la reflexión de la luz en el sensor MAX30102 generó resultados contradictorios destaca la necesidad de una definición precisa de criterios para evitar interpretaciones erróneas. Estas relaciones subrayan la importancia de la coherencia lógica en cada etapa del proyecto para garantizar su éxito y la eficacia de los resultados.

![IMG-20231122-WA0027](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/e32c1388-18b7-437b-8448-b6936737eb02)

Imagen sensor MAX30102 roto

![IMG-20231120-WA0000](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/461a26c3-1119-4e7a-952a-91f4947e68c8)

Imagen PCB mal hecha (mas grande que la impresion 3D)

https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/065c1322-e40c-4aee-8773-e29e4a1edb80

Video desarrollo informe en Latex

https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/1f3ae2bc-34a6-4c58-bf50-ab89b6563e59

Video configuracion de sensores

https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/5c604b4e-9cd4-4f18-9a60-6d6966930030

Video sensor MAX30102

![Screenshot_2023-11-15-13-04-03-709_com google android gm](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/3ce2912b-654f-478a-a91b-0b3c96605587)

Imagen error gnd

![IMG-20231114-WA0023](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/e4f7401f-6553-42d6-899f-17534533a136)

Imagen Error GND PCB

![IMG-20231117-WA0009](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/8708c568-2ebe-432a-80cc-ea6f3298ea87)

Imagen Trabajo de la PCB

### Album de fotos de pulpos

![e73ef0d3-fcd4-4bc7-ada3-7cdd4ced5268](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/1b9d912e-545f-487d-aaa9-ac9a849c4dd2)
![f538ac86-3a06-463a-8443-4ef47fb8c2ca](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/da3411f3-6f16-4963-b0be-06e488b683f9)
![IMG-20231114-WA0015](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/40195b84-76cf-4c8b-924a-cbb95dee8118)
![IMG-20231114-WA0018](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/cc2d171a-f275-4914-a0ae-d637f1828c48)
![IMG-20231114-WA0019](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/3e2fbeeb-4191-49f3-85a9-90e98365ab5e)

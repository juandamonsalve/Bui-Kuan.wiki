#### Diagramas de flujo sobre las diferentes tareas que realiza el proyecto

![image](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/bb57ff93-510b-47ef-a2cf-3b267286255b)

Imagen diagrama de flujo sistema embebidos

![image](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/5e80bcda-0eeb-4089-95e2-b13e02cc3764)

Imagen explacion funcionamiento sensor LM393

![image](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/73bd4411-ea4c-4933-b269-0dd1b8dca1b9)

Imagen diagram teoría del control

#### Código sobre las diferentes pruebas unitarias de sensores y actuadores

## Circular Buffer

from ucollections import deque


class CircularBuffer(object):
    ''' Very simple implementation of a circular buffer based on deque '''
    def __init__(self, max_size):
        self.data = deque((), max_size, True)
        self.max_size = max_size

    def __len__(self):
        return len(self.data)

    def is_empty(self):
        return not bool(self.data)

    def append(self, item):
        try:
            self.data.append(item)
        except IndexError:
            # deque full, popping 1st item out
            self.data.popleft()
            self.data.append(item)

    def pop(self):
        return self.data.popleft()

    def clear(self):
        self.data = deque((), self.max_size, True)

    def pop_head(self):
        buffer_size = len(self.data)
        temp = self.data
        if buffer_size == 1:
            pass
        elif buffer_size > 1:
            self.data.clear()
            for x in range(buffer_size - 1):
                self.data = temp.popleft()
        else:
            return 0
        return temp.popleft()

##frec


#### Diagramas o código explicado sobre el cómo interactúa con otras interfaces

Recopilacion(main): 
Este código principal inicia un temporizador (Timer) que ejecuta la función "desborde" cada segundo. Dentro de esta función, se verifica si ciertas condiciones relacionadas con las mediciones de pulso (BPM), saturación de oxígeno (SpO2), y temperatura son cumplidas. En caso afirmativo, se imprime un mensaje indicando los valores medidos y se presenta una estructura visual en forma de asteriscos.El objeto "ole dB" de la clase "Pulso" se instancia, y luego se llama al método "muestra" para inicializar y configurar el sensor de pulso MAX 30102. Este sensor realiza mediciones de pulso, SpO2, y temperatura. Los resultados se almacenan en las variables "datos", "datos2", y "datos 3" respectivamente.
MAX30102: 
El programa destinado al sensor MAX 30102 se ha diseñado para medir la frecuencia cardíaca (HR) y la saturación de oxígeno en sangre (SpO2) utilizando la biblioteca MAX 30105.h para la comunicación con el sensor. En la sección de configuración (setup), se establece la comunicación con el sensor y se definen los parámetros necesarios para asegurar un funcionamiento adecuado. Durante la ejecución principal (loop), se obtienen las lecturas del sensor para HR y SpO2, y estos valores se visualizan en el monitor serial para su seguimiento y análisis. Se ha incorporado un mecanismo de manejo de errores para identificar posibles problemas de comunicación con el sensor, mejorando la robustez del programa.

Luego, El programa utiliza las bibliotecas machine, utime, max 30102, time, ssd1306, y framebuf. Comienza definiendo un objeto Pulso que tiene atributos para almacenar datos relacionados con la frecuencia cardíaca (BPM), la saturación de oxígeno en sangre (SpO2), y la temperatura del sensor. La función muestra inicia la comunicación con el sensor MAX 30102 a través de I2C y configura sus parámetros. Luego, realiza una lectura continua de los datos de los sensores de luz roja e infrarroja, convierte estas lecturas en BPM y SpO2 utilizando factores de conversión predefinidos, y almacena estos datos en los atributos correspondientes del objeto Pulso. Además, calcula la frecuencia cardíaca y muestra los resultados por consola. La función pantalla configura y controla una pantalla OLED SSD1306. Muestra un icono inicial y luego alterna entre la visualización de un mensaje de bienvenida y la lectura en tiempo real del voltaje del sensor. Es importante mencionar que el código incluye un bucle infinito en la función pantalla, que permite la actualización continua de la pantalla con información en tiempo real. Además, utiliza una paleta de iconos almacenados en archivos PBM (Portable Bitmap).

Tambien, Este código en Micro Python implementa la medición de saturación de oxígeno utilizando el sensor MAX 30102, el sensor de temperatura MLX90614 y una pantalla OLED SSD1306. La configuración inicial incluye la importación de los módulos necesarios, como pulsómetro, y la definición de la comunicación I2C a través de SoftI2C. Se crea una instancia del sensor de temperatura mlx90614.MLX90614 y un objeto SSD1306_I2C para la pantalla OLED. La funcionalidad principal del código se basa en un temporizador (Timer) que ejecuta periódicamente la función de desborde cada segundo. En esta función, se comparan las lecturas de BPM, SpO2 y temperatura con umbrales específicos. Si se cumplen ciertas condiciones, se formatean los datos y se muestran en la pantalla OLED. Este proceso se repite de manera continua, proporcionando actualizaciones regulares. La medición real comienza con la creación de una instancia de la clase Pulso llamada oled. Al llamar al método muestra de esta instancia, se inicia la adquisición de datos del sensor MAX 30102. La función realiza la conversión de datos y establece la lógica para calcular la frecuencia cardíaca (BPM) y la saturación de oxígeno (SpO2). Los resultados se almacenan en variables, y el flujo del programa sigue ejecutándose en un bucle continuo. Este código presenta una integración efectiva de sensores y pantalla OLED para medir y visualizar la saturación de oxígeno en tiempo real. La implementación del temporizador garantiza actualizaciones regulares en la pantalla, ofreciendo una interfaz de usuario dinámica y de fácil interpretación.

OLEDSSD1306:
La biblioteca es un controlador SSD1306 OLED para Micro Python, compatible con las interfaces I2C y SPI, desarrollado por Adafruit. Este componente es esencial en el proyecto, ya que facilita la interacción con la pantalla OLED y el control de su visualización. La clase principal, SSD1306, ofrece métodos para diversas funciones, como inicialización, apagado, ajuste de contraste, inversión, y manipulación de contenido en el framebuffer. Además, las subclases SSD1306 I2C y SSD1306 SPI proporcionan implementaciones específicas para las interfaces I2C y SPI, respectivamente, simplificando las operaciones de escritura de comandos y datos en la pantalla. En conjunto, estas clases abstraen la complejidad de la manipulación directa de registros y facilitan la integración de la pantalla OLED en el proyecto.

MLX90614:
El código implementa un controlador para el sensor de temperatura por infrarrojos (IR) MLX90614 en MicroPython. La clase SensorBase proporciona métodos para la lectura de datos de 16 bits desde registros específicos, así como funciones para convertir estas lecturas en temperaturas ambiente y de objeto. La resolución de la medición (0.02 grados por LSB) y la conversión de Kelvin a Celsius se aplican para obtener lecturas precisas. La clase MLX90614 hereda de SensorBase e inicializa el sensor con la dirección predeterminada 0x5a. También detecta la configuración del sensor para determinar si es de doble zona. La clase MLX90615 está diseñada para el sensor MLX90615 con dirección 0x5b y una única zona térmica. Se utiliza la interfaz I2C para la comunicación con el sensor, y se emplean funciones específicas de lectura de registros para obtener las temperaturas ambiente y de objeto. El código incorpora manejo de excepciones para casos específicos, como la detección de un dispositivo con una sola termopila cuando se intenta leer la segunda temperatura del objeto.

Este código en Micro Python utiliza el sensor de temperatura MLX90614 y la pantalla OLED SSD1306 para medir y visualizar la temperatura en tiempo real. La comunicación I2C se establece mediante Soft I2C, y se crea una instancia del sensor de temperatura mlx90614.MLX90614 y del objeto SSD1306 I2C para la pantalla OLED. El bucle principal (while True) realiza continuamente la lectura de la temperatura del sensor mediante sensor.read_object_temp(). El valor se imprime en la consola y se formatea como una cadena para su visualización en la pantalla OLED. Los datos se muestran junto con una etiqueta indicando que se trata de la temperatura. El proceso se repite indefinidamente, con una breve pausa de 1 milisegundo entre cada ciclo del bucle para evitar la sobreexposición de datos en la pantalla. Después de cada ciclo, la pantalla se borra (oled.fill(0)) para prepararse para la próxima actualización. Este código proporciona una implementación simple y efectiva para medir y visualizar la temperatura en tiempo real utilizando el sensor MLX90614 y una pantalla OLED.

LM393: El programa implementa un buffer circular utilizando la clase Circular Buffer. Este buffer se utiliza para almacenar datos de respiración, y su tamaño máximo está definido por el parámetro max_size proporcionado al iniciar la clase. La lógica del buffer circular se basa en la estructura deque de Micro Python (ucollections.deque). Cuando se añaden nuevos elementos al buffer mediante el método append, el programa maneja la sobrecarga del buffer eliminando el elemento más antiguo. El método pop elimina y devuelve el elemento más antiguo del buffer, y el método clear reinicia el buffer vaciándose.

#### Otros códigos y plataformas usadas (Nodejs, appinventor, etc).
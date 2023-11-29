#### Diagramas de flujo sobre las diferentes tareas que realiza el proyecto

![image](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/bb57ff93-510b-47ef-a2cf-3b267286255b)

Imagen diagrama de flujo sistema embebidos

![image](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/5e80bcda-0eeb-4089-95e2-b13e02cc3764)

Imagen explacion funcionamiento sensor LM393

![image](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/73bd4411-ea4c-4933-b269-0dd1b8dca1b9)

Imagen diagrama teoría del control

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

![IMG_20231110_174322](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/c0170f17-eee6-43f8-80d0-057aa5d6b8b4)

Imagen codigo 

##frec

from machine import Pin, Timer, SoftI2C
import time
import freccar
from freccar import Respiraciones

import ssd1306

i2c = SoftI2C(scl=Pin(22), sda=Pin(21), freq=100000)

oled_width = 128
oled_height = 64
oled = ssd1306.SSD1306_I2C(oled_width, oled_height, i2c)


def reset_respirations(timer):
    global respiraciones_obj
    res= respiraciones_obj.respiraciones / 2  # Guarda la mitad de las respiraciones en una variable
    print("Respiraciones en el último minuto: ", res)
    if res< 10:
        oled.fill(0)
        oled.text(str(int(res)), 15, 0)
        oled.text('Bradipnea', 0, 10)
        oled.text('Acudir a:', 0, 20)
        oled.text('Atencion Medica', 0, 30)
        oled.show()
        time.sleep_ms(1000)
    elif res > 30:
        oled.fill(0)
        oled.text(str(int(res)), 15, 0)
        oled.text('Taquipnea', 0, 10)
        oled.text('Acudir a:', 0, 20)
        oled.text('Atencion Medica', 0, 30)
        oled.show()
        time.sleep_ms(1000)
    else:
        oled.fill(0)
        oled.text(str(int(res)), 15, 0)
        oled.show()
        time.sleep_ms(1000)
    respiraciones_obj.respiraciones = 0  # Reset the respirations count

#Configura el temporizador para resetear el contador cada minuto
timer = Timer(0)
timer.init(period=6000, mode=Timer.PERIODIC, callback=reset_respirations)  # Set the period to 60000 milliseconds (1 minute)

respiraciones_obj = Respiraciones()
respiraciones_obj.muestra()

## freccar

from machine import Pin
import time

class Respiraciones():
    def __init__(self):
        self.respiraciones = 0

    def muestra(self):
        last_state = 0  # Initialize last_state
        sensor = Pin(14, Pin.IN)
        print("Sensores conectados, iniciando.")
        while True:
            current_state = sensor.value()
            if current_state != last_state:
                if current_state == 1:
                    self.respiraciones += 1  # Use self.respiraciones instead of respirations
                last_state = current_state
            time.sleep(0.03)  # espera un poco para la siguiente lectura

![IMG-20231102-WA0005](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/c9659260-b11c-4118-9c81-06b2599efb9f)

Imagen codigo

## MAX30102

import uerrno
from machine import SoftI2C
from ustruct import unpack
from utime import sleep_ms, ticks_diff, ticks_ms

from circular_buffer import CircularBuffer

#I2C address (7-bit address)
MAX3010X_I2C_ADDRESS = 0x57  #Right-shift of 0xAE, 0xAF

#Status Registers
MAX30105_INT_STAT_1 = 0x00
MAX30105_INT_STAT_2 = 0x01
MAX30105_INT_ENABLE_1 = 0x02
MAX30105_INT_ENABLE_2 = 0x03

#FIFO Registers
MAX30105_FIFO_WRITE_PTR = 0x04
MAX30105_FIFO_OVERFLOW = 0x05
MAX30105_FIFO_READ_PTR = 0x06
MAX30105_FIFO_DATA = 0x07

#Configuration Registers
MAX30105_FIFO_CONFIG = 0x08
MAX30105_MODE_CONFIG = 0x09
MAX30105_PARTICLE_CONFIG = 0x0A  #Sometimes listed as 'SPO2' in datasheet (pag.11)
MAX30105_LED1_PULSE_AMP = 0x0C  #IR
MAX30105_LED2_PULSE_AMP = 0x0D  #RED
MAX30105_LED3_PULSE_AMP = 0x0E  #GREEN (when available)
MAX30105_LED_PROX_AMP = 0x10
MAX30105_MULTI_LED_CONFIG_1 = 0x11
MAX30105_MULTI_LED_CONFIG_2 = 0x12

#Die Temperature Registers
MAX30105_DIE_TEMP_INT = 0x1F
MAX30105_DIE_TEMP_FRAC = 0x20
MAX30105_DIE_TEMP_CONFIG = 0x21

#Proximity Function Registers
MAX30105_PROX_INT_THRESH = 0x30

#Part ID Registers
MAX30105_REVISION_ID = 0xFE
MAX30105_PART_ID = 0xFF  # Should always be 0x15. Identical for MAX30102.

#MAX30105 Commands
#Interrupt configuration (datasheet pag 13, 14)
MAX30105_INT_A_FULL_MASK = ~0b10000000
MAX30105_INT_A_FULL_ENABLE = 0x80
MAX30105_INT_A_FULL_DISABLE = 0x00

MAX30105_INT_DATA_RDY_MASK = ~0b01000000
MAX30105_INT_DATA_RDY_ENABLE = 0x40
MAX30105_INT_DATA_RDY_DISABLE = 0x00

MAX30105_INT_ALC_OVF_MASK = ~0b00100000
MAX30105_INT_ALC_OVF_ENABLE = 0x20
MAX30105_INT_ALC_OVF_DISABLE = 0x00

MAX30105_INT_PROX_INT_MASK = ~0b00010000
MAX30105_INT_PROX_INT_ENABLE = 0x10
MAX30105_INT_PROX_INT_DISABLE = 0x00

MAX30105_INT_DIE_TEMP_RDY_MASK = ~0b00000010
MAX30105_INT_DIE_TEMP_RDY_ENABLE = 0x02
MAX30105_INT_DIE_TEMP_RDY_DISABLE = 0x00

#FIFO data queue configuration
MAX30105_SAMPLE_AVG_MASK = ~0b11100000
MAX30105_SAMPLE_AVG_1 = 0x00
MAX30105_SAMPLE_AVG_2 = 0x20
MAX30105_SAMPLE_AVG_4 = 0x40
MAX30105_SAMPLE_AVG_8 = 0x60
MAX30105_SAMPLE_AVG_16 = 0x80
MAX30105_SAMPLE_AVG_32 = 0xA0

MAX30105_ROLLOVER_MASK = 0xEF
MAX30105_ROLLOVER_ENABLE = 0x10
MAX30105_ROLLOVER_DISABLE = 0x00
#Mask for 'almost full' interrupt (defaults to 32 samples)
MAX30105_A_FULL_MASK = 0xF0

#Mode configuration commands (page 19)
MAX30105_SHUTDOWN_MASK = 0x7F
MAX30105_SHUTDOWN = 0x80
MAX30105_WAKEUP = 0x00
MAX30105_RESET_MASK = 0xBF
MAX30105_RESET = 0x40

MAX30105_MODE_MASK = 0xF8
MAX30105_MODE_RED_ONLY = 0x02
MAX30105_MODE_RED_IR_ONLY = 0x03
MAX30105_MODE_MULTI_LED = 0x07

#Particle sensing configuration commands (pgs 19-20)
MAX30105_ADC_RANGE_MASK = 0x9F
MAX30105_ADC_RANGE_2048 = 0x00
MAX30105_ADC_RANGE_4096 = 0x20
MAX30105_ADC_RANGE_8192 = 0x40
MAX30105_ADC_RANGE_16384 = 0x60

MAX30105_SAMPLERATE_MASK = 0xE3
MAX30105_SAMPLERATE_50 = 0x00
MAX30105_SAMPLERATE_100 = 0x04
MAX30105_SAMPLERATE_200 = 0x08
MAX30105_SAMPLERATE_400 = 0x0C
MAX30105_SAMPLERATE_800 = 0x10
MAX30105_SAMPLERATE_1000 = 0x14
MAX30105_SAMPLERATE_1600 = 0x18
MAX30105_SAMPLERATE_3200 = 0x1C

MAX30105_PULSE_WIDTH_MASK = 0xFC
MAX30105_PULSE_WIDTH_69 = 0x00
MAX30105_PULSE_WIDTH_118 = 0x01
MAX30105_PULSE_WIDTH_215 = 0x02
MAX30105_PULSE_WIDTH_411 = 0x03

#LED brightness level. It affects the distance of detection.
MAX30105_PULSE_AMP_LOWEST = 0x02  # 0.4mA  - Presence detection of ~4 inch
MAX30105_PULSE_AMP_LOW = 0x1F  # 6.4mA  - Presence detection of ~8 inch
MAX30105_PULSE_AMP_MEDIUM = 0x7F  # 25.4mA - Presence detection of ~8 inch
MAX30105_PULSE_AMP_HIGH = 0xFF  # 50.0mA - Presence detection of ~12 inch

#Multi-LED Mode configuration (datasheet pag 22)
MAX30105_SLOT1_MASK = 0xF8
MAX30105_SLOT2_MASK = 0x8F
MAX30105_SLOT3_MASK = 0xF8
MAX30105_SLOT4_MASK = 0x8F
SLOT_NONE = 0x00
SLOT_RED_LED = 0x01
SLOT_IR_LED = 0x02
SLOT_GREEN_LED = 0x03
SLOT_NONE_PILOT = 0x04
SLOT_RED_PILOT = 0x05
SLOT_IR_PILOT = 0x06
SLOT_GREEN_PILOT = 0x07

MAX_30105_EXPECTED_PART_ID = 0x15

#Size of the queued readings
STORAGE_QUEUE_SIZE = 4


#Data structure to hold the last readings
class SensorData:
    def __init__(self):
        self.red = CircularBuffer(STORAGE_QUEUE_SIZE)
        self.IR = CircularBuffer(STORAGE_QUEUE_SIZE)
        self.green = CircularBuffer(STORAGE_QUEUE_SIZE)


#Sensor class
class MAX30102(object):
    def __init__(self,
                 i2c: SoftI2C,
                 i2c_hex_address=MAX3010X_I2C_ADDRESS,
                 ):
        self.i2c_address = i2c_hex_address
        self._i2c = i2c
        self._active_leds = None
        self._pulse_width = None
        self._multi_led_read_mode = None
        #Store current config values to compute acquisition frequency
        self._sample_rate = None
        self._sample_avg = None
        self._acq_frequency = None
        self._acq_frequency_inv = None
        # Circular buffer of readings from the sensor
        self.sense = SensorData()

    #Sensor setup method
    def setup_sensor(self, led_mode=2, adc_range=16384, sample_rate=400,
                     led_power=MAX30105_PULSE_AMP_MEDIUM, sample_avg=8,
                     pulse_width=411):
        #Reset the sensor's registers from previous configurations
        self.soft_reset()

        #Set the number of samples to be averaged by the chip to 8
        self.set_fifo_average(sample_avg)

        #Allow FIFO queues to wrap/roll over
        self.enable_fifo_rollover()

        #Set the LED mode to the default value of 2 (RED + IR)
        #Note: the 3rd mode is available only with MAX30105
        self.set_led_mode(led_mode)

        #Set the ADC range to default value of 16384
        self.set_adc_range(adc_range)

        #Set the sample rate to the default value of 400
        self.set_sample_rate(sample_rate)

        #Set the Pulse Width to the default value of 411
        self.set_pulse_width(pulse_width)

        #Set the LED brightness to the default value of 'low'
        self.set_pulse_amplitude_red(led_power)
        self.set_pulse_amplitude_it(led_power)
        self.set_pulse_amplitude_green(led_power)
        self.set_pulse_amplitude_proximity(led_power)

        #Clears the FIFO
        self.clear_fifo()

    def __del__(self):
        self.shutdown()

    #Methods to read the two interrupt flags
    def get_int_1(self):
        # Load the Interrupt 1 status (configurable) from the register
        rev_id = self.i2c_read_register(MAX30105_INT_STAT_1)
        return rev_id

    def get_int_2(self):
        #Load the Interrupt 2 status (DIE_TEMP_DRY) from the register
        rev_id = self.i2c_read_register(MAX30105_INT_STAT_2)
        return rev_id

    #Methods to set up the interrupt flags
    def enable_a_full(self):
        #Enable the almost full interrupt (datasheet pag. 13)
        self.bitmask(MAX30105_INT_ENABLE_1, MAX30105_INT_A_FULL_MASK, MAX30105_INT_A_FULL_ENABLE)

    def disable_a_full(self):
        #Disable the almost full interrupt (datasheet pag. 13)
        self.bitmask(MAX30105_INT_ENABLE_1, MAX30105_INT_A_FULL_MASK, MAX30105_INT_A_FULL_DISABLE)

    def enable_data_rdy(self):
        #Enable the new FIFO data ready interrupt (datasheet pag. 13)
        self.bitmask(MAX30105_INT_ENABLE_1, MAX30105_INT_DATA_RDY_MASK, MAX30105_INT_DATA_RDY_ENABLE)

    def disable_data_rdy(self):
        #Disable the new FIFO data ready interrupt (datasheet pag. 13)
        self.bitmask(MAX30105_INT_ENABLE_1, MAX30105_INT_DATA_RDY_MASK, MAX30105_INT_DATA_RDY_DISABLE)

    def enable_alc_ovf(self):
        #Enable the ambient light limit interrupt (datasheet pag. 13)
        self.bitmask(MAX30105_INT_ENABLE_1, MAX30105_INT_ALC_OVF_MASK, MAX30105_INT_ALC_OVF_ENABLE)

    def disable_alc_ovf(self):
        #Disable the ambient light limit interrupt (datasheet pag. 13)
        self.bitmask(MAX30105_INT_ENABLE_1, MAX30105_INT_ALC_OVF_MASK, MAX30105_INT_ALC_OVF_DISABLE)

    def enable_prox_int(self):
        #Enable the proximity interrupt (datasheet pag. 13)
        self.bitmask(MAX30105_INT_ENABLE_1, MAX30105_INT_PROX_INT_MASK, MAX30105_INT_PROX_INT_ENABLE)

    def disable_prox_int(self):
        #Disable the proximity interrupt (datasheet pag. 13)
        self.bitmask(MAX30105_INT_ENABLE_1, MAX30105_INT_PROX_INT_MASK, MAX30105_INT_PROX_INT_DISABLE)

    def enable_die_temp_rdy(self):
        #Enable the die temp. conversion finish interrupt (datasheet pag. 13)
        self.bitmask(MAX30105_INT_ENABLE_2, MAX30105_INT_DIE_TEMP_RDY_MASK, MAX30105_INT_DIE_TEMP_RDY_ENABLE)

    def disable_die_temp_rdy(self):
        #Disable the die temp. conversion finish interrupt (datasheet pag. 13)
        self.bitmask(MAX30105_INT_ENABLE_2, MAX30105_INT_DIE_TEMP_RDY_MASK, MAX30105_INT_DIE_TEMP_RDY_DISABLE)

        #Configuration reset

    def soft_reset(self):
        #When the RESET bit is set to one, all configuration, threshold,
        #and data registers are reset to their power-on-state through
        #a power-on reset. The RESET bit is cleared automatically back to zero
        #after the reset sequence is completed. (datasheet pag. 19)
        self.set_bitmask(MAX30105_MODE_CONFIG, MAX30105_RESET_MASK, MAX30105_RESET)
        curr_status = -1
        while not ((curr_status & MAX30105_RESET) == 0):
            sleep_ms(10)
            curr_status = ord(self.i2c_read_register(MAX30105_MODE_CONFIG))

    #Power states methods
    def shutdown(self):
        #Put IC into low power mode (datasheet pg. 19)
        #During shutdown the IC will continue to respond to I2C commands but 
        #will not update with or take new readings (such as temperature).
        self.set_bitmask(MAX30105_MODE_CONFIG, MAX30105_SHUTDOWN_MASK, MAX30105_SHUTDOWN)

    def wakeup(self):
        #Pull IC out of low power mode (datasheet pg. 19)
        self.set_bitmask(MAX30105_MODE_CONFIG, MAX30105_SHUTDOWN_MASK, MAX30105_WAKEUP)

        #LED Configuration

    def set_led_mode(self, LED_mode):
        #Set LED mode: select which LEDs are used for sampling 
        #Options: RED only, RED + IR only, or ALL (datasheet pag. 19)        
        if LED_mode == 1:
            self.set_bitmask(MAX30105_MODE_CONFIG, MAX30105_MODE_MASK, MAX30105_MODE_RED_ONLY)
        elif LED_mode == 2:
            self.set_bitmask(MAX30105_MODE_CONFIG, MAX30105_MODE_MASK, MAX30105_MODE_RED_IR_ONLY)
        elif LED_mode == 3:
            self.set_bitmask(MAX30105_MODE_CONFIG, MAX30105_MODE_MASK, MAX30105_MODE_MULTI_LED)
        else:
            raise ValueError('Wrong LED mode:{0}!'.format(LED_mode))

        #Multi-LED Mode Configuration: enable the reading of the LEDs
        #depending on the chosen mode
        self.enable_slot(1, SLOT_RED_LED)
        if LED_mode > 1:
            self.enable_slot(2, SLOT_IR_LED)
        if LED_mode > 2:
            self.enable_slot(3, SLOT_GREEN_LED)

        #Store the LED mode used to control how many bytes to read from
        #FIFO buffer in multiLED mode: a sample is made of 3 bytes
        self._active_leds = LED_mode
        self._multi_led_read_mode = LED_mode * 3

    #ADC Configuration
    def set_adc_range(self, ADC_range):
        #ADC range: set the range of the conversion
        #Options: 2048, 4096, 8192, 16384
        #Current draw: 7.81pA. 15.63pA, 31.25pA, 62.5pA per LSB.
        if ADC_range == 2048:
            r = MAX30105_ADC_RANGE_2048
        elif ADC_range == 4096:
            r = MAX30105_ADC_RANGE_4096
        elif ADC_range == 8192:
            r = MAX30105_ADC_RANGE_8192
        elif ADC_range == 16384:
            r = MAX30105_ADC_RANGE_16384
        else:
            raise ValueError('Wrong ADC range:{0}!'.format(ADC_range))

        self.set_bitmask(MAX30105_PARTICLE_CONFIG, MAX30105_ADC_RANGE_MASK, r)

    #Sample Rate Configuration
    def set_sample_rate(self, sample_rate):
        #Sample rate: select the number of samples taken per second.
        #Options: 50, 100, 200, 400, 800, 1000, 1600, 3200
        #Note: in theory, the resulting acquisition frequency for the end user
        #is sampleRate/sampleAverage. However, it is worth testing it before 
        #assuming that the sensor can effectively sustain that frequency
        #given its configuration.
        if sample_rate == 50:
            sr = MAX30105_SAMPLERATE_50
        elif sample_rate == 100:
            sr = MAX30105_SAMPLERATE_100
        elif sample_rate == 200:
            sr = MAX30105_SAMPLERATE_200
        elif sample_rate == 400:
            sr = MAX30105_SAMPLERATE_400
        elif sample_rate == 800:
            sr = MAX30105_SAMPLERATE_800
        elif sample_rate == 1000:
            sr = MAX30105_SAMPLERATE_1000
        elif sample_rate == 1600:
            sr = MAX30105_SAMPLERATE_1600
        elif sample_rate == 3200:
            sr = MAX30105_SAMPLERATE_3200
        else:
            raise ValueError('Wrong sample rate:{0}!'.format(sample_rate))

        self.set_bitmask(MAX30105_PARTICLE_CONFIG, MAX30105_SAMPLERATE_MASK, sr)

        #Store the sample rate and recompute the acq. freq.
        self._sample_rate = sample_rate
        self.update_acquisition_frequency()

    #Pulse width Configuration
    def set_pulse_width(self, pulse_width):
        #Pulse width of LEDs: The longer the pulse width the longer range of
        #detection. At 69us and 0.4mA it's about 2 inches,
        #at 411us and 0.4mA it's about 6 inches.
        if pulse_width == 69:
            pw = MAX30105_PULSE_WIDTH_69
        elif pulse_width == 118:
            pw = MAX30105_PULSE_WIDTH_118
        elif pulse_width == 215:
            pw = MAX30105_PULSE_WIDTH_215
        elif pulse_width == 411:
            pw = MAX30105_PULSE_WIDTH_411
        else:
            raise ValueError('Wrong pulse width:{0}!'.format(pulse_width))
        self.set_bitmask(MAX30105_PARTICLE_CONFIG, MAX30105_PULSE_WIDTH_MASK, pw)

        #Store the pulse width
        self._pulse_width = pw

    #LED Pulse Amplitude Configuration methods
    def set_active_leds_amplitude(self, amplitude):
        if self._active_leds > 0:
            self.set_pulse_amplitude_red(amplitude)
        if self._active_leds > 1:
            self.set_pulse_amplitude_it(amplitude)
        if self._active_leds > 2:
            self.set_pulse_amplitude_green(amplitude)

    def set_pulse_amplitude_red(self, amplitude):
        self.i2c_set_register(MAX30105_LED1_PULSE_AMP, amplitude)

    def set_pulse_amplitude_it(self, amplitude):
        self.i2c_set_register(MAX30105_LED2_PULSE_AMP, amplitude)

    def set_pulse_amplitude_green(self, amplitude):
        self.i2c_set_register(MAX30105_LED3_PULSE_AMP, amplitude)

    def set_pulse_amplitude_proximity(self, amplitude):
        self.i2c_set_register(MAX30105_LED_PROX_AMP, amplitude)

    def set_proximity_threshold(self, thresh_msb):
        # Set the IR ADC count that will trigger the beginning of particle-
        # sensing mode.The threshMSB signifies only the 8 most significant-bits
        # of the ADC count. (datasheet page 24)
        self.i2c_set_register(MAX30105_PROX_INT_THRESH, thresh_msb)

    #FIFO averaged samples number Configuration
    def set_fifo_average(self, number_of_samples):
        #FIFO sample avg: set the number of samples to be averaged by the chip.
        #Options: MAX30105_SAMPLE_AVG_1, 2, 4, 8, 16, 32
        if number_of_samples == 1:
            ns = MAX30105_SAMPLE_AVG_1
        elif number_of_samples == 2:
            ns = MAX30105_SAMPLE_AVG_2
        elif number_of_samples == 4:
            ns = MAX30105_SAMPLE_AVG_4
        elif number_of_samples == 8:
            ns = MAX30105_SAMPLE_AVG_8
        elif number_of_samples == 16:
            ns = MAX30105_SAMPLE_AVG_16
        elif number_of_samples == 32:
            ns = MAX30105_SAMPLE_AVG_32
        else:
            raise ValueError(
                'Wrong number of samples:{0}!'.format(number_of_samples))
        self.set_bitmask(MAX30105_FIFO_CONFIG, MAX30105_SAMPLE_AVG_MASK, ns)

        #Store the number of averaged samples and recompute the acq. freq.
        self._sample_avg = number_of_samples
        self.update_acquisition_frequency()

    def update_acquisition_frequency(self):
        if None in [self._sample_rate, self._sample_avg]:
            return
        else:
            self._acq_frequency = self._sample_rate / self._sample_avg
            from math import ceil

            #Compute the time interval to wait before taking a good measure
            #(see note in setSampleRate() method)
            self._acq_frequency_inv = int(ceil(1000 / self._acq_frequency))

    def get_acquisition_frequency(self):
        return self._acq_frequency

    def clear_fifo(self):
        #Resets all points to start in a known state
        #Datasheet page 15 recommends clearing FIFO before beginning a read
        self.i2c_set_register(MAX30105_FIFO_WRITE_PTR, 0)
        self.i2c_set_register(MAX30105_FIFO_OVERFLOW, 0)
        self.i2c_set_register(MAX30105_FIFO_READ_PTR, 0)

    def enable_fifo_rollover(self):
        #FIFO rollover: enable to allow FIFO tro wrap/roll over
        self.set_bitmask(MAX30105_FIFO_CONFIG, MAX30105_ROLLOVER_MASK, MAX30105_ROLLOVER_ENABLE)

    def disable_fifo_rollover(self):
        #FIFO rollover: disable to disallow FIFO tro wrap/roll over
        self.set_bitmask(MAX30105_FIFO_CONFIG, MAX30105_ROLLOVER_MASK, MAX30105_ROLLOVER_DISABLE)

    def set_fifo_almost_full(self, number_of_samples):
        #Set number of samples to trigger the almost full interrupt (page 18)
        #Power on default is 32 samples. Note it is reverse: 0x00 is 
        #32 samples, 0x0F is 17 samples
        self.set_bitmask(MAX30105_FIFO_CONFIG, MAX30105_A_FULL_MASK, number_of_samples)

    def get_write_pointer(self):
        #Read the FIFO Write Pointer from the register
        wp = self.i2c_read_register(MAX30105_FIFO_WRITE_PTR)
        return wp

    def get_read_pointer(self):
        #Read the FIFO Read Pointer from the register
        wp = self.i2c_read_register(MAX30105_FIFO_READ_PTR)
        return wp

    #Die Temperature method: returns the temperature in C
    def read_temperature(self):
        #DIE_TEMP_RDY interrupt must be enabled
        #Config die temperature register to take 1 temperature sample
        self.i2c_set_register(MAX30105_DIE_TEMP_CONFIG, 0x01)

        #Poll for bit to clear, reading is then complete
        reading = ord(self.i2c_read_register(MAX30105_INT_STAT_2))
        sleep_ms(100)
        while (reading & MAX30105_INT_DIE_TEMP_RDY_ENABLE) > 0:
            reading = ord(self.i2c_read_register(MAX30105_INT_STAT_2))
            sleep_ms(1)

        #Read die temperature register (integer)
        tempInt = ord(self.i2c_read_register(MAX30105_DIE_TEMP_INT))
        # Causes the clearing of the DIE_TEMP_RDY interrupt
        tempFrac = ord(self.i2c_read_register(MAX30105_DIE_TEMP_FRAC))

        #Calculate temperature (datasheet pg. 23)
        return float(tempInt) + (float(tempFrac) * 0.0625)

    def set_prox_int_tresh(self, val):
        #Set the PROX_INT_THRESH (see proximity function on datasheet, pag 10)
        self.i2c_set_register(MAX30105_PROX_INT_THRESH, val)

    #DeviceID and Revision methods
    def read_part_id(self):
        #Load the Device ID from the register
        part_id = self.i2c_read_register(MAX30105_PART_ID)
        return part_id

    def check_part_id(self):
        #Checks the correctness of the Device ID
        part_id = ord(self.read_part_id())
        return part_id == MAX_30105_EXPECTED_PART_ID

    def get_revision_id(self):
        #Load the Revision ID from the register
        rev_id = self.i2c_read_register(MAX30105_REVISION_ID)
        return ord(rev_id)

    #Time slots management for multi-LED operation mode
    def enable_slot(self, slot_number, device):
        #In multi-LED mode, each sample is split into up to four time slots, 
        #SLOT1 through SLOT4. These control registers determine which LED is
        #active in each time slot. (datasheet pag 22)
        #Devices are SLOT_RED_LED or SLOT_RED_PILOT (proximity)
        #Assigning a SLOT_RED_LED will pulse LED
        #Assigning a SLOT_RED_PILOT will detect the proximity
        if slot_number == 1:
            self.bitmask(MAX30105_MULTI_LED_CONFIG_1, MAX30105_SLOT1_MASK, device)
        elif slot_number == 2:
            self.bitmask(MAX30105_MULTI_LED_CONFIG_1, MAX30105_SLOT2_MASK, device << 4)
        elif slot_number == 3:
            self.bitmask(MAX30105_MULTI_LED_CONFIG_2, MAX30105_SLOT3_MASK, device)
        elif slot_number == 4:
            self.bitmask(MAX30105_MULTI_LED_CONFIG_2, MAX30105_SLOT4_MASK, device << 4)
        else:
            raise ValueError('Wrong slot number:{0}!'.format(slot_number))

    def disable_slots(self):
        #Clear all the slots assignments
        self.i2c_set_register(MAX30105_MULTI_LED_CONFIG_1, 0)
        self.i2c_set_register(MAX30105_MULTI_LED_CONFIG_2, 0)

    #Low-level I2C Communication
    def i2c_read_register(self, REGISTER, n_bytes=1):
        self._i2c.writeto(self.i2c_address, bytearray([REGISTER]))
        return self._i2c.readfrom(self.i2c_address, n_bytes)

    def i2c_set_register(self, REGISTER, VALUE):
        self._i2c.writeto(self.i2c_address, bytearray([REGISTER, VALUE]))
        return

    #Given a register, read it, mask it, and then set the thing
    def set_bitmask(self, REGISTER, MASK, NEW_VALUES):
        newCONTENTS = (ord(self.i2c_read_register(REGISTER)) & MASK) | NEW_VALUES
        self.i2c_set_register(REGISTER, newCONTENTS)
        return

    #Given a register, read it and mask it
    def bitmask(self, reg, slotMask, thing):
        originalContents = ord(self.i2c_read_register(reg))
        originalContents = originalContents & slotMask
        self.i2c_set_register(reg, originalContents | thing)

    def fifo_bytes_to_int(self, fifo_bytes):
        value = unpack(">i", b'\x00' + fifo_bytes)
        return (value[0] & 0x3FFFF) >> self._pulse_width

    #Returns how many samples are available
    def available(self):
        number_of_samples = len(self.sense.red)
        return number_of_samples

    #Get a new red value
    def get_red(self):
        #Check the sensor for new data for 250ms
        if self.safe_check(250):
            return self.sense.red.pop_head()
        else:
            #Sensor failed to find new data
            return 0

    #Get a new IR value
    def get_ir(self):
        #Check the sensor for new data for 250ms
        if self.safe_check(250):
            return self.sense.IR.pop_head()
        else:
            #Sensor failed to find new data
            return 0

    #Get a new green value
    def get_green(self):
        # Check the sensor for new data for 250ms
        if self.safe_check(250):
            return self.sense.green.pop_head()
        else:
            #Sensor failed to find new data
            return 0

    #Note: the following 3 functions are the equivalent of using 'getFIFO'
    #methods of the SparkFun library
    #Pops the next red value in storage (if available)
    def pop_red_from_storage(self):
        if len(self.sense.red) == 0:
            return 0
        else:
            return self.sense.red.pop()

    #Pops the next IR value in storage (if available)
    def pop_ir_from_storage(self):
        if len(self.sense.IR) == 0:
            return 0
        else:
            return self.sense.IR.pop()

    #Pops the next green value in storage (if available)
    def pop_green_from_storage(self):
        if len(self.sense.green) == 0:
            return 0
        else:
            return self.sense.green.pop()

    #(useless - for comparison purposes only)
    def next_sample(self):
        if self.available():
            #With respect to the SparkFun library, using a deque object 
            #allows us to avoid manually advancing of the tail
            return True

    #Polls the sensor for new data
    def check(self):
        #Call continuously to poll the sensor for new data.
        read_pointer = ord(self.get_read_pointer())
        write_pointer = ord(self.get_write_pointer())

        #Do we have new data?
        if read_pointer != write_pointer:
            # Calculate the number of readings we need to get from sensor
            number_of_samples = write_pointer - read_pointer

            #Wrap condition (return to the beginning of 32 samples)
            if number_of_samples < 0:
                number_of_samples += 32

            for i in range(number_of_samples):
                #Read a number of bytes equal to activeLEDs*3 (= 1 sample)
                fifo_bytes = self.i2c_read_register(MAX30105_FIFO_DATA,
                                                    self._multi_led_read_mode)

                #Convert the readings from bytes to integers, depending
                #on the number of active LEDs
                if self._active_leds > 0:
                    self.sense.red.append(
                        self.fifo_bytes_to_int(fifo_bytes[0:3])
                    )

                if self._active_leds > 1:
                    self.sense.IR.append(
                        self.fifo_bytes_to_int(fifo_bytes[3:6])
                    )

                if self._active_leds > 2:
                    self.sense.green.append(
                        self.fifo_bytes_to_int(fifo_bytes[6:9])
                    )

                return True

        else:
            return False

    #Check for new data but give up after a certain amount of time
    def safe_check(self, max_time_to_check):
        mark_time = ticks_ms()
        while True:
            if ticks_diff(ticks_ms(), mark_time) > max_time_to_check:
                # Timeout reached
                return False
            if self.check():
                #new data found
                return True
            sleep_ms(1)

## MLX90614:

import ustruct

class SensorBase:

	def read16(self, register):
		data = self.i2c.readfrom_mem(self.address, register, 2)
		return ustruct.unpack('<H', data)[0]

	def read_temp(self, register):
		temp = self.read16(register);
		# apply measurement resolution (0.02 degrees per LSB)
		temp *= .02;
		# Kelvin to Celcius
		temp -= 273.15;
		return temp;

	def read_ambient_temp(self):
		return self.read_temp(self._REGISTER_TA)

	def read_object_temp(self):
		return self.read_temp(self._REGISTER_TOBJ1)

	def read_object2_temp(self):
		if self.dual_zone:
			return self.read_temp(self._REGISTER_TOBJ2)
		else:
			raise RuntimeError("Device only has one thermopile")

	@property
	def ambient_temp(self):
		return self.read_ambient_temp()

	@property
	def object_temp(self):
		return self.read_object_temp()

	@property
	def object2_temp(self):
		return self.read_object2_temp()

class MLX90614(SensorBase):

	_REGISTER_TA = 0x06
	_REGISTER_TOBJ1 = 0x07
	_REGISTER_TOBJ2 = 0x08

	def __init__(self, i2c, address=0x5a):
		self.i2c = i2c
		self.address = address
		_config1 = i2c.readfrom_mem(address, 0x25, 2)
		_dz = ustruct.unpack('<H', _config1)[0] & (1<<6)
		self.dual_zone = True if _dz else False

class MLX90615(SensorBase):

	_REGISTER_TA = 0x26
	_REGISTER_TOBJ1 = 0x27

	def __init__(self, i2c, address=0x5b):
		self.i2c = i2c
		self.address = address
		self.dual_zone = False


## Pulsometro

from machine import sleep, SoftI2C, Pin, I2C, ADC # Importamos el módulo machine
from utime import ticks_diff, ticks_us
from max30102 import MAX30102, MAX30105_PULSE_AMP_MEDIUM
import utime
import time #Importamos el módulo de tiempo time https://docs.python.org/es/3/library/time.html
from ssd1306 import SSD1306_I2C  # Importamos el módulo de funcionamiento de la OLED 
import framebuf # Módulo para visualizar imagenes en pbm

led = Pin(2,Pin.OUT)
class Pulso():
    def __init__ (self):
		self.datos=0
		self.datos2=0
		self.datos3=0
			
    def muestra (self):
		
        i2c = SoftI2C(sda=Pin(23),  
                      scl=Pin(19),  
                      freq=400000)  
        sensor = MAX30102(i2c=i2c)
        
        if sensor.i2c_address not in i2c.scan():
            print("Sensor no encontrado.")
            return
        
        elif not (sensor.check_part_id()):
            print("ID de dispositivo I2C no correspondiente a MAX30102 o MAX30105.")
            return
        
        else:
            print("Sensor conectado y reconocido.")
        
        print("Configurando el sensor con la configuración predeterminada.", '\n')
        sensor.setup_sensor()
        sensor.set_sample_rate(400)
        sensor.set_fifo_average(8)
        sensor.set_active_leds_amplitude(MAX30105_PULSE_AMP_MEDIUM)
        sleep(1)
        dato3 =(sensor.read_temperature()) # ("Leyendo temperatura en °C.", '\n')
        self.datos3 = dato3
        compute_frequency = True
        print("Iniciando la adquisición de datos de los registros RED e IR...", '\n')
        sleep(1)
        t_start = ticks_us()
        samples_n = 0
        
        while True:
			
            sensor.check()
            if sensor.available():
                red_reading = sensor.pop_red_from_storage()
                ir_reading = sensor.pop_ir_from_storage() #("Sensor_R",red_reading, "Sensor_IR", ir_reading)
                f_conversion=0.00742
                dato = red_reading*f_conversion
                self.datos=dato #("BPM",dato)
                utime.sleep(8)    
                f1_conversion= 0.0016
                dato2 = ir_reading*f_conversion
                self.datos2=dato2 #("SpO2",dato2)
                utime.sleep(8)                
                
                if compute_frequency:
                    if ticks_diff(ticks_us(), t_start) >= 999999:
                        f_HZ = samples_n
                        samples_n = 0 #("Adquiriendo frecuencia = ", f_HZ)
                        t_start = ticks_us()
                    else:
                        samples_n = samples_n + 1
  	
  	def pantalla (self):
		
		ancho = 128  # Definimos el ancho de la OLED
		alto = 64    # Definimos el alto de la OLED
		
		i2c = I2C(0, scl=Pin(22), sda=Pin(21))  #Definimos los pines de la OLED SCL y SDA para ssd1306 y sh1106(otra)
		oled = SSD1306_I2C(ancho, alto, i2c)

		def buscar_icono(ruta):
			
			dibujo = open(ruta, "rb")  # Abrir en modo lectura de bits https://python-intermedio.readthedocs.io/es/latest/open_function.html
			dibujo.readline() # metodo para ubicarse en la primera linea de los bist
			xy = dibujo.readline() # ubicarnos en la segunda linea
			x = int(xy.split()[0])  # split  devuelve una lista de los elementos de la variable solo 2 elemetos
			y = int(xy.split()[1])
			icono = bytearray(dibujo.read())  # guardar en matriz de bites
			dibujo.close()
			return framebuf.FrameBuffer(icono, x, y, framebuf.MONO_HLSB)  #Utilizamos el metodo MONO_HLSB
		print(i2c.scan())

		oled.blit(buscar_icono("areandina/cisco.pbm"), 0, 0) # ruta y sitio de ubicación del directorio
		oled.show()  #mostrar en la oled
		time.sleep(3) # Espera de 3 segundos
		oled.fill(0)
		oled.show()
		 
		oled.text('Welcome to the', 0, 10)
		oled.text('Areandina', 0, 30)
		oled.text('Wilson Perez', 0, 50)
		oled.show()
		time.sleep(4)
		 
		oled.fill(1)
		oled.show()
		time.sleep(2)
		oled.fill(0)
		oled.show()
		 
		while True:
			oled.fill(0)
			conversion_factor = 3.3 / (65535)
			val= int(sensor.read_u16())
			voltaje = float (sensor.read_u16()*conversion_factor)
			oled.text("************",0,0)    
			oled.text("Lectura",10,10)
			oled.text(str(val),10,20)
			oled.text("Voltaje",10,30)                
			oled.text(str(voltaje),0,40)
			oled.text("************",0,50)
			oled.show()
			
			print("Voltaje =", voltaje)
			time.sleep(0.25)  

https://youtu.be/HWK6Ddg8HGs
Video explicacion codigo

## SPO2temp

from pulsometro import Pulso
from machine import Timer,SoftI2C, Pin
import time
import mlx90614
import ssd1306
from ulab import numpy as np
import utime

i2c = SoftI2C(scl=Pin(22), sda=Pin(21), freq=100000)
sensor = mlx90614.MLX90614(i2c)

oled_width = 128
oled_height = 64
oled = ssd1306.SSD1306_I2C(oled_width, oled_height, i2c)

oled.fill(0)
oled.text('Iniciando.', 0, 10)
oled.show()
time.sleep_ms(1000)


def desborde (Timer):
        if oledC.datos <= 30 and oledC.datos2 >= 31 or oledC.datos3 >= 10:
            print("BPM={:02} SpO2={:02}% Temp={:02} °C ".format(oledC.datos, oledC.datos2, oledC.datos3))
            datos_string= str("{:.3f}".format(oledC.datos))
            datos2_string= str("{:.3f}".format(oledC.datos2))
            temperature_string = str("{:.3f}".format(sensor.read_object_temp()))
            if oledC.datos <60:
                    oled.fill(0)
                    oled.text('LPM:'+datos_string, 15, 0)
                    oled.text('Bicardia', 0, 10)
                    oled.text('Acudir a:', 0, 20)
                    oled.text('Atencion Medica', 0, 30)
                    oled.show()
                    time.sleep_ms(1000)
            
            elif oledC.datos > 100:
                    oled.fill(0)
                    oled.text('LPM:'+datos_string, 15, 0)
                    oled.text('Taquicardia', 0, 10)
                    oled.text('Acudir a:', 0, 20)
                    oled.text('Atencion Medica', 0, 30)
                    oled.show()
                    time.sleep_ms(1000)
            else:
                    oled.fill(0)
                    oled.text('LPM:'+datos_string, 15, 25)
                    oled.show()
                    
            time.sleep_ms(5000)
                        
            if oledC.datos2 < 79:
                        oled.fill(0)
                        oled.text('SpO2:'+datos2_string, 15, 0)
                        oled.text('Hipoxiasevera', 0, 10)
                        oled.text('Acudir a:', 0, 20)
                        oled.text('Atencion Medica', 0, 30)
                        oled.show()
                        time.sleep_ms(1000)
            
            elif oledC.datos2 < 83:
                        oled.fill(0)
                        oled.text('SpO2:'+datos2_string, 15, 0)
                        oled.text('Hipoxiamoderada', 0, 10)
                        oled.text('Acudir a:', 0, 20)
                        oled.text('Atencion Medica', 0, 30)
                        oled.show()
                        time.sleep_ms(1000)
            elif oledC.datos2 < 87:
                        oled.fill(0)
                        oled.text('Hipoxialeve', 0, 10)
                        oled.text('Seguimiento', 0, 20)
                        oled.show()
                        time.sleep_ms(1000)
            elif oledC.datos2 > 100:
                        oled.fill(0)
                        oled.text('SpO2 alto', 0, 10)
                        oled.text('Acudir a:', 0, 20)
                        oled.text('Atencion Medica', 0, 30)
                        oled.show()
                        time.sleep_ms(1000)
            else:
                         oled.fill(0)
                         oled.text('SpO2:'+datos2_string, 15, 25)
                         oled.show()
                         
            time.sleep_ms(5000)
            
            if sensor.read_object_temp()>37.5:
                              oled.fill(0)
                              oled.text('Temp:'+temperature_string, 15, 0)
                              oled.text('Fiebre', 0, 10)
                              oled.text('Acudir a:', 0, 20)
                              oled.text('Atencion Medica', 0, 30)
                              oled.show()
                              time.sleep_ms(1000)
            if sensor.read_object_temp()<35:
                              oled.fill(0)
                              oled.text('Temp:'+temperature_string, 15, 0)
                              oled.text('Hipotermia', 0, 10)
                              oled.text('Acudir a:', 0, 20)
                              oled.text('Atencion Medica', 0, 30)
                              oled.show()
                              time.sleep_ms(1000)
            else:
                              oled.fill(0)
                              oled.text('Temperatura:', 15, 10)
                              oled.text(temperature_string, 15, 30)
                              oled.show()
                              time.sleep_ms(1000)

#Inicializa la variable para rastrear la ejecución de desborde
desborde_executed = False

temporiza = Timer(0)
temporiza.init(period=1000,mode=Timer.PERIODIC,callback=desborde)

oledC = Pulso()
oledC.muestra()

## SPO2
import pulsometro
from pulsometro import Pulso
from machine import Timer,SoftI2C, Pin
import time
import mlx90614
import ssd1306


i2c = SoftI2C(scl=Pin(22), sda=Pin(21), freq=100000)
sensor = mlx90614.MLX90614(i2c)

oled_width = 128
oled_height = 64
oled = ssd1306.SSD1306_I2C(oled_width, oled_height, i2c)

temporiza = Timer(0)
def desborde (Timer):
    
    if oledC.datos <= 30 and oledC.datos2 >= 31 or oledC.datos3 >= 10:
        print("BPM={:02} SpO2={:02}% Temp={:02} °C ".format(oledC.datos, oledC.datos2, oledC.datos3))
        datos_string= str("{:.3f}".format(oledC.datos))
        datos2_string= str("{:.3f}".format(oledC.datos2))
        temperature_string = str("{:.3f}".format(sensor.read_object_temp()))
        oled.text('Datos:', 15, 10)
        oled.text('BPM:'+datos_string, 15, 25)
        oled.text('SpO2:'+datos2_string, 15, 35)
        oled.text('Temp:'+temperature_string, 15, 45)
        oled.show()
        time.sleep_ms(60)
        oled.fill(0)

temporiza.init(period=1000,mode=Timer.PERIODIC,callback=desborde)
oledC = Pulso()
oledC.muestra()

## ssd1306

import time
import framebuf

#register definitions
SET_CONTRAST        = const(0x81)
SET_ENTIRE_ON       = const(0xa4)
SET_NORM_INV        = const(0xa6)
SET_DISP            = const(0xae)
SET_MEM_ADDR        = const(0x20)
SET_COL_ADDR        = const(0x21)
SET_PAGE_ADDR       = const(0x22)
SET_DISP_START_LINE = const(0x40)
SET_SEG_REMAP       = const(0xa0)
SET_MUX_RATIO       = const(0xa8)
SET_COM_OUT_DIR     = const(0xc0)
SET_DISP_OFFSET     = const(0xd3)
SET_COM_PIN_CFG     = const(0xda)
SET_DISP_CLK_DIV    = const(0xd5)
SET_PRECHARGE       = const(0xd9)
SET_VCOM_DESEL      = const(0xdb)
SET_CHARGE_PUMP     = const(0x8d)


class SSD1306:
    def __init__(self, width, height, external_vcc):
        self.width = width
        self.height = height
        self.external_vcc = external_vcc
        self.pages = self.height // 8
        #Note the subclass must initialize self.framebuf to a framebuffer.
        #This is necessary because the underlying data buffer is different
        #between I2C and SPI implementations (I2C needs an extra byte).
        self.poweron()
        self.init_display()

    def init_display(self):
        for cmd in (
            SET_DISP | 0x00, # off
            #address setting
            SET_MEM_ADDR, 0x00, # horizontal
            #resolution and layout
            SET_DISP_START_LINE | 0x00,
            SET_SEG_REMAP | 0x01, # column addr 127 mapped to SEG0
            SET_MUX_RATIO, self.height - 1,
            SET_COM_OUT_DIR | 0x08, # scan from COM[N] to COM0
            SET_DISP_OFFSET, 0x00,
            SET_COM_PIN_CFG, 0x02 if self.height == 32 else 0x12,
            #timing and driving scheme
            SET_DISP_CLK_DIV, 0x80,
            SET_PRECHARGE, 0x22 if self.external_vcc else 0xf1,
            SET_VCOM_DESEL, 0x30, # 0.83*Vcc
            #display
            SET_CONTRAST, 0xff, # maximum
            SET_ENTIRE_ON, # output follows RAM contents
            SET_NORM_INV, # not inverted
            #charge pump
            SET_CHARGE_PUMP, 0x10 if self.external_vcc else 0x14,
            SET_DISP | 0x01): # on
            self.write_cmd(cmd)
        self.fill(0)
        self.show()

    def poweroff(self):
        self.write_cmd(SET_DISP | 0x00)

    def contrast(self, contrast):
        self.write_cmd(SET_CONTRAST)
        self.write_cmd(contrast)

    def invert(self, invert):
        self.write_cmd(SET_NORM_INV | (invert & 1))

    def show(self):
        x0 = 0
        x1 = self.width - 1
        if self.width == 64:
            # displays with width of 64 pixels are shifted by 32
            x0 += 32
            x1 += 32
        self.write_cmd(SET_COL_ADDR)
        self.write_cmd(x0)
        self.write_cmd(x1)
        self.write_cmd(SET_PAGE_ADDR)
        self.write_cmd(0)
        self.write_cmd(self.pages - 1)
        self.write_framebuf()

    def fill(self, col):
        self.framebuf.fill(col)

    def pixel(self, x, y, col):
        self.framebuf.pixel(x, y, col)

    def scroll(self, dx, dy):
        self.framebuf.scroll(dx, dy)

    def text(self, string, x, y, col=1):
        self.framebuf.text(string, x, y, col)


class SSD1306_I2C(SSD1306):
    def __init__(self, width, height, i2c, addr=0x3c, external_vcc=False):
        self.i2c = i2c
        self.addr = addr
        self.temp = bytearray(2)
        #Add an extra byte to the data buffer to hold an I2C data/command byte
        #to use hardware-compatible I2C transactions.  A memoryview of the
        #buffer is used to mask this byte from the framebuffer operations
        #(without a major memory hit as memoryview doesn't copy to a separate
        #buffer).
        self.buffer = bytearray(((height // 8) * width) + 1)
        self.buffer[0] = 0x40  # Set first byte of data buffer to Co=0, D/C=1
        self.framebuf = framebuf.FrameBuffer1(memoryview(self.buffer)[1:], width, height)
        super().__init__(width, height, external_vcc)

    def write_cmd(self, cmd):
        self.temp[0] = 0x80 # Co=1, D/C#=0
        self.temp[1] = cmd
        self.i2c.writeto(self.addr, self.temp)

    def write_framebuf(self):
        # Blast out the frame buffer using a single I2C transaction to support
        # hardware I2C interfaces.
        self.i2c.writeto(self.addr, self.buffer)

    def poweron(self):
        pass


class SSD1306_SPI(SSD1306):
    def __init__(self, width, height, spi, dc, res, cs, external_vcc=False):
        self.rate = 10 * 1024 * 1024
        dc.init(dc.OUT, value=0)
        res.init(res.OUT, value=0)
        cs.init(cs.OUT, value=1)
        self.spi = spi
        self.dc = dc
        self.res = res
        self.cs = cs
        self.buffer = bytearray((height // 8) * width)
        self.framebuf = framebuf.FrameBuffer1(self.buffer, width, height)
        super().__init__(width, height, external_vcc)

    def write_cmd(self, cmd):
        self.spi.init(baudrate=self.rate, polarity=0, phase=0)
        self.cs.high()
        self.dc.low()
        self.cs.low()
        self.spi.write(bytearray([cmd]))
        self.cs.high()

    def write_framebuf(self):
        self.spi.init(baudrate=self.rate, polarity=0, phase=0)
        self.cs.high()
        self.dc.high()
        self.cs.low()
        self.spi.write(self.buffer)
        self.cs.high()

    def poweron(self):
        self.res.high()
        time.sleep_ms(1)
        self.res.low()
        time.sleep_ms(1000)
        self.res.high()

## temperatura:

import time
import mlx90614
import ssd1306
from machine import SoftI2C, Pin


i2c = SoftI2C(scl=Pin(22), sda=Pin(21), freq=100000)
sensor = mlx90614.MLX90614(i2c)

oled_width = 128
oled_height = 64
oled = ssd1306.SSD1306_I2C(oled_width, oled_height, i2c)

while True:
    print("{:.3f}".format(sensor.read_object_temp()))
    temperature_string = str("{:.3f}".format(sensor.read_object_temp()))
    oled.text('Temperatura:', 15, 10)
    oled.text(temperature_string, 15, 30)
    oled.show()
    time.sleep_ms(1)
    oled.fill(0) 
    time.sleep_ms(10000)

## main

import pulsometro
from pulsometro import Pulso
from machine import Timer

temporiza = Timer(0)
def desborde (Timer):
    print("*\n"*40)
    
    if oledC.datos <= 30 and oledC.datos2 >= 31 or oledC.datos3 >= 10:
        print("BPM={:02} p SpO2={:02}%  Temp={:02} °C ".format(oledC.datos, oledC.datos2, oledC.datos3))
        
        print("*"*40)
        
temporiza.init(period=1000,mode=Timer.PERIODIC,callback=desborde)
oledC = Pulso()
oledC.muestra()
#oledC = telegramM.Telebot()
#oledC.pantalla()

#def derecha():
#pass
    #oledC.conectar()      
#_thread.start_new_thread(derecha, ())


#def izquierda():
#oxig = pulsimetro.Pulso()
#oxig.muestra()   
#_thread.start_new_thread(izquierda, ())

#### Diagramas o código explicado sobre el cómo interactúa con otras interfaces

Recopilacion(main): 
Este código principal inicia un temporizador (Timer) que ejecuta la función "desborde" cada segundo. Dentro de esta función, se verifica si ciertas condiciones relacionadas con las mediciones de pulso (BPM), saturación de oxígeno (SpO2), y temperatura son cumplidas. En caso afirmativo, se imprime un mensaje indicando los valores medidos y se presenta una estructura visual en forma de asteriscos.El objeto "ole dB" de la clase "Pulso" se instancia, y luego se llama al método "muestra" para inicializar y configurar el sensor de pulso MAX 30102. Este sensor realiza mediciones de pulso, SpO2, y temperatura. Los resultados se almacenan en las variables "datos", "datos2", y "datos 3" respectivamente.

MAX30102: 
El programa destinado al sensor MAX 30102 se ha diseñado para medir la frecuencia cardíaca (HR) y la saturación de oxígeno en sangre (SpO2) utilizando la biblioteca MAX 30105.h para la comunicación con el sensor. En la sección de configuración (setup), se establece la comunicación con el sensor y se definen los parámetros necesarios para asegurar un funcionamiento adecuado. Durante la ejecución principal (loop), se obtienen las lecturas del sensor para HR y SpO2, y estos valores se visualizan en el monitor serial para su seguimiento y análisis. Se ha incorporado un mecanismo de manejo de errores para identificar posibles problemas de comunicación con el sensor, mejorando la robustez del programa.

Luego, El programa utiliza las bibliotecas machine, utime, max 30102, time, ssd1306, y framebuf. Comienza definiendo un objeto Pulso que tiene atributos para almacenar datos relacionados con la frecuencia cardíaca (BPM), la saturación de oxígeno en sangre (SpO2), y la temperatura del sensor. La función muestra inicia la comunicación con el sensor MAX 30102 a través de I2C y configura sus parámetros. Luego, realiza una lectura continua de los datos de los sensores de luz roja e infrarroja, convierte estas lecturas en BPM y SpO2 utilizando factores de conversión predefinidos, y almacena estos datos en los atributos correspondientes del objeto Pulso. Además, calcula la frecuencia cardíaca y muestra los resultados por consola. La función pantalla configura y controla una pantalla OLED SSD1306. Muestra un icono inicial y luego alterna entre la visualización de un mensaje de bienvenida y la lectura en tiempo real del voltaje del sensor. Es importante mencionar que el código incluye un bucle infinito en la función pantalla, que permite la actualización continua de la pantalla con información en tiempo real. Además, utiliza una paleta de iconos almacenados en archivos PBM (Portable Bitmap).

Tambien, Este código en Micro Python implementa la medición de saturación de oxígeno utilizando el sensor MAX 30102, el sensor de temperatura MLX90614 y una pantalla OLED SSD1306. La configuración inicial incluye la importación de los módulos necesarios, como pulsómetro, y la definición de la comunicación I2C a través de SoftI2C. Se crea una instancia del sensor de temperatura mlx90614.MLX90614 y un objeto SSD1306_I2C para la pantalla OLED. La funcionalidad principal del código se basa en un temporizador (Timer) que ejecuta periódicamente la función de desborde cada segundo. En esta función, se comparan las lecturas de BPM, SpO2 y temperatura con umbrales específicos. Si se cumplen ciertas condiciones, se formatean los datos y se muestran en la pantalla OLED. Este proceso se repite de manera continua, proporcionando actualizaciones regulares. La medición real comienza con la creación de una instancia de la clase Pulso llamada oled. Al llamar al método muestra de esta instancia, se inicia la adquisición de datos del sensor MAX 30102. La función realiza la conversión de datos y establece la lógica para calcular la frecuencia cardíaca (BPM) y la saturación de oxígeno (SpO2). Los resultados se almacenan en variables, y el flujo del programa sigue ejecutándose en un bucle continuo. Este código presenta una integración efectiva de sensores y pantalla OLED para medir y visualizar la saturación de oxígeno en tiempo real. La implementación del temporizador garantiza actualizaciones regulares en la pantalla, ofreciendo una interfaz de usuario dinámica y de fácil interpretación.

![IMG_3957](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/440190ad-8cb4-4fa9-b6e4-df040faba847)

Imagen sensor MAX30102

OLEDSSD1306:
La biblioteca es un controlador SSD1306 OLED para Micro Python, compatible con las interfaces I2C y SPI, desarrollado por Adafruit. Este componente es esencial en el proyecto, ya que facilita la interacción con la pantalla OLED y el control de su visualización. La clase principal, SSD1306, ofrece métodos para diversas funciones, como inicialización, apagado, ajuste de contraste, inversión, y manipulación de contenido en el framebuffer. Además, las subclases SSD1306 I2C y SSD1306 SPI proporcionan implementaciones específicas para las interfaces I2C y SPI, respectivamente, simplificando las operaciones de escritura de comandos y datos en la pantalla. En conjunto, estas clases abstraen la complejidad de la manipulación directa de registros y facilitan la integración de la pantalla OLED en el proyecto.

![IMG_3960](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/637249a5-6f9d-40ac-8094-6cae4126af01)

Imagen pantalla oled

MLX90614:
El código implementa un controlador para el sensor de temperatura por infrarrojos (IR) MLX90614 en MicroPython. La clase SensorBase proporciona métodos para la lectura de datos de 16 bits desde registros específicos, así como funciones para convertir estas lecturas en temperaturas ambiente y de objeto. La resolución de la medición (0.02 grados por LSB) y la conversión de Kelvin a Celsius se aplican para obtener lecturas precisas. La clase MLX90614 hereda de SensorBase e inicializa el sensor con la dirección predeterminada 0x5a. También detecta la configuración del sensor para determinar si es de doble zona. La clase MLX90615 está diseñada para el sensor MLX90615 con dirección 0x5b y una única zona térmica. Se utiliza la interfaz I2C para la comunicación con el sensor, y se emplean funciones específicas de lectura de registros para obtener las temperaturas ambiente y de objeto. El código incorpora manejo de excepciones para casos específicos, como la detección de un dispositivo con una sola termopila cuando se intenta leer la segunda temperatura del objeto.

Este código en Micro Python utiliza el sensor de temperatura MLX90614 y la pantalla OLED SSD1306 para medir y visualizar la temperatura en tiempo real. La comunicación I2C se establece mediante Soft I2C, y se crea una instancia del sensor de temperatura mlx90614.MLX90614 y del objeto SSD1306 I2C para la pantalla OLED. El bucle principal (while True) realiza continuamente la lectura de la temperatura del sensor mediante sensor.read_object_temp(). El valor se imprime en la consola y se formatea como una cadena para su visualización en la pantalla OLED. Los datos se muestran junto con una etiqueta indicando que se trata de la temperatura. El proceso se repite indefinidamente, con una breve pausa de 1 milisegundo entre cada ciclo del bucle para evitar la sobreexposición de datos en la pantalla. Después de cada ciclo, la pantalla se borra (oled.fill(0)) para prepararse para la próxima actualización. Este código proporciona una implementación simple y efectiva para medir y visualizar la temperatura en tiempo real utilizando el sensor MLX90614 y una pantalla OLED.

![IMG_3962](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/dcfe465c-2a7c-46a1-965e-06c04b8652d8)

Imagen sensor MLX90614

LM393: El programa implementa un buffer circular utilizando la clase Circular Buffer. Este buffer se utiliza para almacenar datos de respiración, y su tamaño máximo está definido por el parámetro max_size proporcionado al iniciar la clase. La lógica del buffer circular se basa en la estructura deque de Micro Python (ucollections.deque). Cuando se añaden nuevos elementos al buffer mediante el método append, el programa maneja la sobrecarga del buffer eliminando el elemento más antiguo. El método pop elimina y devuelve el elemento más antiguo del buffer, y el método clear reinicia el buffer vaciándose.

![IMG_3963](https://github.com/juandamonsalve/Bui-Kuan/assets/144630412/07ee1607-6dd6-465e-b636-e4630f85f295)

Imagen sensor LM393
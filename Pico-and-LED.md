The **Pico_and_LED** library owns five functions. These functions help with controlling a external **LED** with the **Raspberry Pi Pico**.
## Functions
[`Pico_and_LED(int GPIO_Pin)`](https://github.com/Felix-Brodmann/FB_Pico_Lib/wiki/Pico-and-LED/_edit#pico_and_ledint-gpio_pin)

[`int turn_LED_on()`](https://github.com/Felix-Brodmann/FB_Pico_Lib/wiki/Pico-and-LED/_edit#turn_led_on)

[`int turn_LED_off()`](https://github.com/Felix-Brodmann/FB_Pico_Lib/wiki/Pico-and-LED/_edit#turn_led_off)

[`int get_LED_state()`](https://github.com/Felix-Brodmann/FB_Pico_Lib/wiki/Pico-and-LED/_edit#get_led_state)

[`int let_LED_blink(float frequency, int stop)`](https://github.com/Felix-Brodmann/FB_Pico_Lib/wiki/Pico-and-LED/_edit#let_led_blinkfloat-frequency-int-stop)

## Description

### Pico_and_LED(int GPIO_Pin)

**explanation:**  
Initialize a LED Object.

**variables:**  
`GPIO_Pin`	= GPIO Number of the LED. Caution! Pin number is not the GP number.

***

### turn_LED_on()
	
**explanation:**  
Turning a LED on.

**returns:**  
`-1`		= GPIO_Pin is not between 0 and 28.  
`0`		= Function succeeded.

***

### turn_LED_off()
	
**explanation:**  
Turning a LED off.  

**returns:**  
`-1`		= GPIO_Pin is not between 0 and 28.  
`0`		= Function succeeded.

***
### get_LED_state()
	
**explanation:**  
Getting the state of a LED object.

**returns:**  
`-1`		= GPIO_Pin is not between 0 and 28.  
`0`		= LED is on.  
`1`		= LED is off.

***

### let_LED_blink(float frequency, int stop)
	
**explanation:**  
Let a LED blink.

**variables:**  
`frequency`	= The frequency in hertz in which the LED should blink in.  
`stop`	= The number after how many blinks the loop should stop. If it is "-1" the LED will blink forever.  


**returns:**  
`-3`		= The stop value is 0 or lower then -1.  
`-2`		= The frequency is 0 or lower.  
`-1`		= GPIO_Pin is not between 0 and 28.  
`0`		= Function succeeded.
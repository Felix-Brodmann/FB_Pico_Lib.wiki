The **Pico_and_LED** library owns five functions. These functions help with controlling a external **LED** with the **Raspberry Pi Pico**.
## Functions
`Pico_and_LED(int GPIO_Pin)`

`int turn_LED_on()`

`int turn_LED_off()`

`int get_LED_state()`

`int let_LED_blink(float frequency, int stop)`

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

### let_LED_blink(float frequency, int stop)
	
**explanation:**  
Let a LED blink.  

**returns:**  
`-3`		= The stop value is 0 or lower then -1.  
`-2`		= The frequency is 0 or lower.  
`-1`		= GPIO_Pin is not between 0 and 28.  
`0`		= Function succeeded.
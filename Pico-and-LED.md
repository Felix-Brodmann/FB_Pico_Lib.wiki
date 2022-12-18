The **Pico_and_LED** library owns three functions. These functions help with controlling a external **LED** with the **Raspberry Pi Pico**.
## Functions
`int turn_LED_on(int GPIO_Pin)`  




`int turn_LED_off(int GPIO_Pin)`  




`int let_LED_blink(int GPIO_Pin, float frequency, int stop)`  



## Description

### turn_LED_on(int GPIO_Pin)
	
**explanation:**  
Turning a LED on.  

**variables:**  
`GPIO_Pin`	= GPIO Number of the LED. Caution! Pin number is not the GP number.

**returns:**  
`-1`		= GPIO_Pin is not between 0 and 28.  
`0`		= Function succeeded.

***

### turn_LED_off(int GPIO_Pin)
	
**explanation:**  
Turning a LED off.  

**variables:**  
`GPIO_Pin`	= GPIO Number of the LED. Caution! Pin number is not the GP number.

**returns:**  
`-1`		= GPIO_Pin is not between 0 and 28.  
`0`		= Function succeeded.

***

### let_LED_blink(int GPIO_Pin, float frequency, int stop)
	
**explanation:**  
Let a LED blink.  

**variables:**  
`GPIO_Pin`	= GPIO Number of the LED. Caution! Pin number is not the GP number.

**returns:**  
`-3`		= The stop value is 0 or lower then -1.  
`-2`		= The frequency is 0 or lower.  
`-1`		= GPIO_Pin is not between 0 and 28.  
`0`		= Function succeeded.
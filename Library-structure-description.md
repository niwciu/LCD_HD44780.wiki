# Library file structure

```bash 
LCD_HD44780
├───src
│   ├───lcd_hd44780_avr_specific.c
│   ├───lcd_hd44780_avr_specific.h
│   ├───lcd_hd44780_config.h
│   ├───lcd_hd44780_def_char.h
│   ├───lcd_hd44780_driver_commands.h
│   ├───lcd_hd44780_GPIO_interface.h
│   ├───lcd_hd44780.c
│   ├───lcd_hd44780.h
...
```


# Library files description

## lcd_hd44780_avr_specific.c
C file with functions specific to AVR microcontrollers. 
When compiling library for AVR microcontroller, those files need to bee added to the project. (look at the CMakeLists.txt files in examples)  

## lcd_hd44780_avr_specific.h
Header file with functions specific to AVR microcontrollers. 
When compiling library for AVR microcontroller, those files need to bee added to the project. (look at the CMakeLists.txt files in examples)  


## lcd_hd44780_config.h
  Header file for configuration of the library. In this file, it's required to configure:
  - LCD type 
  - Usage of RW Signal/PIN
  - Usage of LCD buffer for displaying the content on the LCD
  - Backlight enable pin active state
  - Which functions from LCD_HD44780 lib you would like to compile and use in your project (by default all functions are added to compilation).  


## lcd_hd44780_def_char.h
Header file for defining user special characters and user special characters banks. Each bank can contain up to 8 characters that are user-defined combinations of characters from defined user-special characters. This allows to creation of different combinations of special characters that can be loaded depending on current application needs.


## lcd_hd44780_driver_commands.h
Header file with defined commands for HD44780 driver.


## lcd_hd44780_GPIO_interface.h
Header file with library interface declaration that needs to be implemented on the drivers' side. Please look at the code examples in the "examples/lcd_driver_intrface_example_implementations" for more details.


## lcd_hd44780.c
Library main C file 


## lcd_hd44780.h
Library main header file with available library functions.
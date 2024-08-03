
# 1. Requirements
- LCD should be connected to uC in 4bit mode 
- LCD RW Pin can be connected to uC or GND -> user must define specific options in library configuration.
- LCD data pins D4-D7 and LCD signal pins can be connected to any pins on any ports on uC side.

# 2. Schematic for possible hardware configurations when using 5V pin tolerant microcontroller
- Using RW pin of the LCD  (set **USE_RW_PIN &nbsp; ON** in lcd_hd44780_config.h)<br><br>
<img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/doc/HW%20connection%20using%20RW.png"   height="400"><br> 
<br><br>
- Without using RW pin of the LCD  (set **USE_RW_PIN &nbsp; OFF** in lcd_hd44780_config.h)
<br><br>
<img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/doc/HW%20connection%20no%20RW.png"   height="400"><br> <br><b>
ATTENTION!<br> 
When using controller that is not 5V pin tolerant, appropriate voltage levels converter should be used for signals: 
  - LCD_DB4, 
  - LCD_DB5, 
  - LCD_DB6, 
  - LCD_DB7, 
  - LCD_RS, 
  - LCD_E,  
  - LCD_RW,
  - LCD_BCKL

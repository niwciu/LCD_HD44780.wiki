
![lcd_hd44780_header](https://github.com/user-attachments/assets/34ef4a66-2f08-4057-8b54-51be6f783df2)


# General description

![GitHub License](https://img.shields.io/github/license/niwciu/LCD_HD44780)
![GitHub top language](https://img.shields.io/github/languages/top/niwciu/LCD_HD44780)
![GitHub Release](https://img.shields.io/github/v/release/niwciu/LCD_HD44780)
![GitHub branch check runs](https://img.shields.io/github/check-runs/niwciu/LCD_HD44780/main) 
![CI Pipeline](https://github.com/niwciu/LCD_HD44780/actions/workflows/CI_Pipeline.yml/badge.svg)
<br><br>
A simple, configurable, cross-platform C library, that allows you to drive any display equipped with an HD44780 driver. Library is completely separated from driver layer so can be used to drive LCD directly with GPIO or through SPI or I2C interface.
The library contains ready-to-run examples for different platforms, as well as templates for driver interfaces that speed up integration process with your projects.
# Useful Links
[**Library GCOVR Report**](https://niwciu.github.io/LCD_HD44780/reports/CCR/lcd_hd44780_report.html)<br>
[**Library Code Complexity Report**](https://niwciu.github.io/LCD_HD44780/reports/CCM/lcd_hd44780.html) <br><br>
[**Code Documentation**](https://niwciu.github.io/LCD_HD44780/doc/LCD_HD44780_lib_doc/html/index.html)<br><br>
[**HD44780 Custom Character Generator**](https://github.com/niwciu/HD44780_CHAR_GENERATOR) - a web tool that allows graphical design of custom characters, combine those characters in char banks and automatic generation of C code for this library.<br>

***

# Implemented features
* Initialize & control LCD to work in 4-bit mode
* With proper driver interface can control LCD using GPIO pins or I2C or SPI interface
* One-direction or bi-direction communication with LCD (predefined time slots or LCD RW pin usage)
* Easy to port on different microcontrollers
* Contain examples of porting to STM32, AVR, ESP8266
* Allows to display strings/chars directly on LCD
* Allows to put strings/chars in buffer and refresh LCD periodically with buffer content
* Allows to define custom chars (more than 8) as well as custom char banks where different combinations of custom characters can be easily loaded to LCD CGRAM
* Provide additional application for designing custom characters and generating C code ready to use with this library (copy-paste).<br> [**HD44780 Custom Character Generator**](https://github.com/niwciu/HD44780_CHAR_GENERATOR)
* Contain functions for displaying on LCD int values as a string representing:
    * int format
    * hex format
    * bin format
* The library has currently predefined following LCD types:
    * 1 line 8 characters (801)
    * 2 line 8 characters (802)
    * 2 lines 16 characters (1602)
    * 2 lines 20 characters (2002)
    * 4 lines 16 characters (1604)
    * 4 lines 20 characters (2004)
* Allows to configure and compile only functionality that will be needed in the project
* Allows to control LCD backlight

***

# ToDo features
 * driver interface examples for SPI mode
 * driver interface examples for I2C mode
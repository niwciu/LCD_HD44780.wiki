# 1. STM32G071RB -bare metal implementation
## Requirements for compiling and running the example:
  1. CMake installed
  2. Make or Ninja installed
  3. ARM GNU Toolchain (gcc-arm-none-eabi) installed
  4. STM32_Programmer_CLI installed
  5. ST-link (placed on Nucleo Board) installed


## Hardware requirements, configuration, and connections
  1. STM32G071 Nucleo-64<br>
     <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/examples/doc/STM32G071RB_Nucleo.png"   width="400"><br> <br> 
  2. LCD Keypad Shield for Arduino<br>
   <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/examples/doc/lcd_keypad_shield.png"   width="400"><br> <br> 
  3. Pin connection between LCD Keypad Shield and Nucleo board<br>
   <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/examples/doc/NucleoSTM32G071_lcd_keypad%20shield_HW_connection.png"   width="800"><br> <br>
   


## LCD_HD44780 library configuration - lcd_hd44780_config.h

  ```C
    /************************************  LCD HARDWARE SETTINGS *******************************
     *   LCD_TYPE -> Set one of the predefined types:
     *               2004 -> 4 lines 20 characters per line
     *               1604 -> 4 lines 16 characters per line
     *               1602 -> 2 lines 16 characters per line
     *   USE_RW_PIN -> Defines HW connection between LCD and uC
     *               ON - when the RW pin is connected
     *               OFF - when the RW pin is not connected
     *  LCD_BCKL_PIN_EN_STATE -> Defines Active state of the LCD backlight enable pin
     *               HIGH - when pin active state is high
     *               LOW - when pin active state is low
     *  LCD_BUFFERING -> Define whether buffering functionalities of the LCD should be added to compilation
     *               ON - add buffering functionality to the compilation
     *               OFF - remove buffering functionality form the compilation
     ********************************************************************************************/
    #define LCD_TYPE        1602
    #define USE_RW_PIN      OFF 

    #define LCD_BCKL_PIN_EN_STATE HIGH

    #define LCD_BUFFERING  ON
  ```

  ```C
    /********************************  LCD LIBRARY COMPILATION SETTINGS ************************
     *      Setting USE_(procedure name) to:
     *          ON  - add specific procedure to compilation
     *          OFF - exclude specific procedure from compilation
    ********************************************************************************************/
    #define USE_DEF_CHAR_FUNCTION           ON
    #define USE_LCD_INT                     ON
    #define USE_LCD_HEX                     ON
    #define USE_LCD_BIN                     ON

    #define USE_LCD_CURSOR_HOME             ON
    #define USE_LCD_CURSOR_ON               ON
    #define USE_LCD_CURSOR_OFF              ON
    #define USE_LCD_BLINKING_CURSOR_ON      ON

    #if LCD_BUFFERING == ON
    #define USE_LCD_BUF_INT                 ON
    #define USE_LCD_BUF_HEX                 ON
    #define USE_LCD_BUF_BIN                 ON
    #endif
  ```


## How to build and run the example
  1. Open the location you want to clone the repository to in your termina
  3. Clone the repository to your preferred localization
      ```bash
      git clone https://github.com/niwciu/LCD_HD44780.git
      ``` 
  4. Enter to  LCD_HD44780/examples/STM32G071RB_NUCLEO_BARE_METAL
      ```bash
      cd ./LCD_HD44780/examples/STM32G071RB_NUCLEO_BARE_METAL
      ``` 
  5. For Make type:
      ```bash
      cmake -S ./ -B Debug -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug
      ```
      ```bash
      cd Debug
      ```
      ```bash 
      make all
      ```
      ```bash 
      make flash
      ``` 
  6. For Ninja type:
      ```bash 
      cmake -S ./ -B Debug -G"Ninja" -DCMAKE_BUILD_TYPE=Debug
      ```
      ```bash
      cd Debug
      ```
      ```bash
      ninja
      ```
      ```bash 
      ninja flash
      ```
   7. In some cases Nucleo board requires plugging out and in a USB port to run the program.

# 2. STM32G474 - STMCubeIDE project generated with LL drivers

## Requirements for compiling and running the example
  1. CMake installed
  2. Make or Ninja installed
  3. ARM GNU Toolchain (gcc-arm-none-eabi) installed
  4. STM32_Programmer_CLI installed
  5. ST-link (placed on Nucleo Board) installed


## Hardware configuration and connections
  1. STM32G474 Nucleo-64<br>
     <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/examples/doc/STM32G474RE_Nucleo.png"   width="400"><br> <br> 
  2. LCD Keypad Shield for Arduino<br>
   <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/examples/doc/lcd_keypad_shield.png"   width="400"><br> <br> 
  3. Pin connection between LCD Keypad Shield and Nucleo board <br>
   <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/examples/doc/NucleoSTM32G474_lcd_keypad%20shield_HW_connection.png"   width="800"><br> <br>


## LCD_HD44780 library configuration - lcd_hd44780_config.h

  ```C
    /************************************  LCD HARDWARE SETTINGS *******************************
     *   LCD_TYPE -> Set one of the predefined types:
     *               2004 -> 4 lines 20 characters per line
     *               1604 -> 4 lines 16 characters per line
     *               1602 -> 2 lines 16 characters per line
     *   USE_RW_PIN -> Defines HW connection between LCD and uC
     *               ON - when the RW pin is connected
     *               OFF - when the RW pin is not connected
     *  LCD_BCKL_PIN_EN_STATE -> Defines Active state of the LCD backlight enable pin
     *               HIGH - when pin active state is high
     *               LOW - when pin active state is low
     *  LCD_BUFFERING -> Define whether buffering functionalities of the LCD should be added to compilation
     *               ON - add buffering functionality to the compilation
     *               OFF - remove buffering functionality form the compilation
     ********************************************************************************************/
    #define LCD_TYPE        1602
    #define USE_RW_PIN      OFF 

    #define LCD_BCKL_PIN_EN_STATE HIGH

    #define LCD_BUFFERING  ON
  ```

  ```C
    /********************************  LCD LIBRARY COMPILATION SETTINGS ************************
     *      Setting USE_(procedure name) to:
     *          ON  - add specific procedure to compilation
     *          OFF - exclude specific procedure from compilation
    ********************************************************************************************/
    #define USE_DEF_CHAR_FUNCTION           ON
    #define USE_LCD_INT                     ON
    #define USE_LCD_HEX                     ON
    #define USE_LCD_BIN                     ON

    #define USE_LCD_CURSOR_HOME             ON
    #define USE_LCD_CURSOR_ON               ON
    #define USE_LCD_CURSOR_OFF              ON
    #define USE_LCD_BLINKING_CURSOR_ON      ON

    #if LCD_BUFFERING == ON
    #define USE_LCD_BUF_INT                 ON
    #define USE_LCD_BUF_HEX                 ON
    #define USE_LCD_BUF_BIN                 ON
    #endif
  ```

## How to build and run the example
  1. Open the location you want to clone the repository to in your terminal
  2. Clone the repository to your preferred localization
      ```bash
      git clone https://github.com/niwciu/LCD_HD44780.git
      ``` 
  3. Enter to  LCD_HD44780/examples/STM32G474RE_NUCLEO_CUBE_IDE_LL/
      ```bash
      cd ./LCD_HD44780/examples/STM32G474RE_NUCLEO_CUBE_IDE_LL
      ``` 
  4. For Make type:
      ```bash
      cmake -S ./ -B Debug -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug
      ```
      ```bash
      cd Debug
      ```
      ```bash 
      make all
      ```
      ```bash 
      make flash
      ``` 
  5. For Ninja type:
      ```bash 
      cmake -S ./ -B Debug -G"Ninja" -DCMAKE_BUILD_TYPE=Debug
      ```
      ```bash
      cd Debug
      ```
      ```bash
      ninja
      ```
      ```bash 
      ninja flash
      ```

# 3. AVR ATmega 328P
## Requirements for compiling and running the example
  1. CMake installed
  2. Make or Ninja installed
  3. AVR 8-bit GNU Toolchain 
  4. AVRdude Installed
  5. USBasp programmer installed and updated

## Hardware configuration and connections
  1. Arduino UNO R3<br>
     <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main//examples/doc/ARDUINO_UNO_R3.png"   width="400"><br> <br> 
  2. USBasp programmer<br>
   <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main//examples/doc/USBasp.png"   width="400"><br> <br>
  3. LCD Keypad Shield for Arduino<br>
   <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/examples/doc/lcd_keypad_shield.png"   width="400"><br> <br> 
  4. Pin connection between LCD Keypad Shield and Nucleo board<br>
   <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main//examples/doc/ARDUINO_UNO_R3_lcd_keypad%20shield_HW_connection.png"   width="800"><br> <br>


## LCD_HD44780 library configuration - lcd_hd44780_config.h

  ```C
    /************************************  LCD HARDWARE SETTINGS *******************************
     *   LCD_TYPE -> Set one of the predefined types:
     *               2004 -> 4 lines 20 characters per line
     *               1604 -> 4 lines 16 characters per line
     *               1602 -> 2 lines 16 characters per line
     *   USE_RW_PIN -> Defines HW connection between LCD and uC
     *               ON - when the RW pin is connected
     *               OFF - when the RW pin is not connected
     ********************************************************************************************/
    #define LCD_TYPE        1602
    #define USE_RW_PIN      OFF 

    #define LCD_BCKL_PIN_EN_STATE HIGH

    #define LCD_BUFFERING  ON
  ```

  ```C
    /********************************  LCD LIBRARY COMPILATION SETTINGS ************************
     *      Setting USE_(procedure name) to:
     *          ON  - add specific procedure to compilation
     *          OFF - exclude specific procedure from compilation
    ********************************************************************************************/
    #define USE_DEF_CHAR_FUNCTION           ON
    #define USE_LCD_INT                     ON
    #define USE_LCD_HEX                     ON
    #define USE_LCD_BIN                     ON

    #define USE_LCD_CURSOR_HOME             ON
    #define USE_LCD_CURSOR_ON               ON
    #define USE_LCD_CURSOR_OFF              ON
    #define USE_LCD_BLINKING_CURSOR_ON      ON

    #if LCD_BUFFERING == ON
    #define USE_LCD_BUF_INT                 ON
    #define USE_LCD_BUF_HEX                 ON
    #define USE_LCD_BUF_BIN                 ON
    #endif
  ```
## How to build and run the example
  1. Open the location you want to clone the repository to in your terminal
  2. Clone the repository to your preferred localization
      ```bash
      git clone https://github.com/niwciu/LCD_HD44780.git
      ``` 
  3. Enter to LCD_HD44780/examples/ATMEGA328P_ARDUINO_UNO_R3 folder
      ```bash
      cd ./LCD_HD44780/examples/ATMEGA328P_ARDUINO_UNO_R3
      ``` 
  4. For Make type:
      ```bash
      cmake -S ./ -B Build -G"Unix Makefiles"
      ``` 
      ```bash
      cd Build
      ``` 
      ```bash
      make all
      ``` 
      ```bash
      make write_fuses
      ``` 
      ```bash
      make flash
      ``` 
  5. For Ninja type:
      ```bash 
      cmake -S ./ -B Build -G"Ninja"
      ```
      ```bash
      cd Build
      ```
      ```bash
      ninja
      ```
      ```bash 
      ninja write_fuses
      ```
      ```bash 
      ninja flash
      ```

# 4. ESP8266 NONOS SDK
## Requirements
  1. Make installed
  2. ESP Toolchain installed according to esspresif doc
     - For Windows:<br>
        https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/get-started/windows-setup.html
     -  For Linux: <br>
        https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/get-started/linux-setup.html
  3. Downloaded Flash Download Tool V3.8.5
  4. ESP8266 NodeMCU V3 installed

## Hardware connections
  1. ESP8266 NodeMCU V3<br>
     <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main//examples/doc/ESP8266_NodeMCU_V3.png"   width="400"><br> <br> 
  2. LCD Keypad Shield for Arduino<br>
   <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/examples/doc/lcd_keypad_shield.png"   width="400"><br> <br> 
  3. Pin connection between LCD Keypad Shield and ESP8266 NoneMCU board<br>
   <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/feature/ReadMe_file_update/examples/doc/ESP8266_NodeMCU_V3_lcd_keypad%20shield_HW_connection.png"   width="800"><br> <br>


## LCD_HD44780 library configuration - lcd_hd44780_config.h

  ```C
    /************************************  LCD HARDWARE SETTINGS *******************************
     *   LCD_TYPE -> Set one of the predefined types:
     *               2004 -> 4 lines 20 characters per line
     *               1604 -> 4 lines 16 characters per line
     *               1602 -> 2 lines 16 characters per line
     *   USE_RW_PIN -> Defines HW connection between LCD and uC
     *               ON - when the RW pin is connected
     *               OFF - when the RW pin is not connected
     ********************************************************************************************/
    #define LCD_TYPE        1602
    #define USE_RW_PIN      OFF 

    #define LCD_BCKL_PIN_EN_STATE HIGH

    #define LCD_BUFFERING  ON
  ```

  ```C
    /********************************  LCD LIBRARY COMPILATION SETTINGS ************************
     *      Setting USE_(procedure name) to:
     *          ON  - add specific procedure to compilation
     *          OFF - exclude specific procedure from compilation
    ********************************************************************************************/
    #define USE_DEF_CHAR_FUNCTION           ON
    #define USE_LCD_INT                     ON
    #define USE_LCD_HEX                     ON
    #define USE_LCD_BIN                     ON

    #define USE_LCD_CURSOR_HOME             ON
    #define USE_LCD_CURSOR_ON               ON
    #define USE_LCD_CURSOR_OFF              ON
    #define USE_LCD_BLINKING_CURSOR_ON      ON

    #if LCD_BUFFERING == ON
    #define USE_LCD_BUF_INT                 ON
    #define USE_LCD_BUF_HEX                 ON
    #define USE_LCD_BUF_BIN                 ON
    #endif
  ```

## How to build and run the example 

### Windows
  1. Open the location you want to clone the repository to in your terminal
  2. Clone the repository to your preferred location
  ```bash
  git clone https://github.com/niwciu/LCD_HD44780.git
  ```
  3. Enter to LCD_HD44780/examples/ESP8266_NONOS_SDK/LCD_HD44780_TEST folder
  ```bash
  cd ./LCD_HD44780/examples/ESP8266_NONOS_SDK/LCD_HD44780_TEST
  ``` 
  4. Clean the project by running clean.bat script
  ```bash
  ./clean.bat
  ``` 
  5. Build the project by running build.bat script
  ```bash
  ./build.bat
  ``` 
  6. Run flash_download_tool_3.8.5
  7. Select "Developer Mode" and "ESP8266 DownloadTool"
  8. Set all fields as it is shown on picture bellow<br>
     <img src="https://raw.githubusercontent.com/niwciu/LCD_HD44780/main/examples/doc/ESP_download_tool_setup.png"   width="900"><br> <br> 
  9. Select COM port on which your NodeMCU board has been installed
  10. Click START to flash the IC
  11. After flash is done pres reset button on your NodeMCU board

### Linux - tbd
# Firmware Foundations & Environment Setup 

## 1. What is a firmware library?

   A firmware library is a structured collection of reusable low-level software modules written in languages such as C or C++, designed to simplify interaction with hardware peripherals in embedded systems. It provides standardized application programming interfaces (APIs) for configuring and controlling components like GPIO, timers, communication interfaces, and sensors, allowing developers to focus on application logic rather than direct register manipulation.

Firmware libraries abstract hardware-specific details and improve code readability, portability, and maintainability. By separating hardware control logic from application code, they enable faster development, easier debugging, and scalable firmware design. In real embedded environments, firmware libraries interact directly with memory-mapped registers, while in educational or simulation projects, this behavior may be emulated for demonstration purposes.

**In firmware development, .c files are used to write the core firmware logic and hardware control code. They contain functions that configure and control microcontroller peripherals such as GPIO, timers, communication interfaces, and sensors.**

**👇Example code of firmware development, .c file**


<img src="https://github.com/user-attachments/assets/6265cbad-5eb5-437b-89b4-c5d3c084b0f3"
     alt="codex" width="370" height="430"/>

***

## 2. Why APIs are important in embedded systems?

APIs (Application Programming Interfaces) are important in embedded systems because they provide a standardized and structured way to interact with hardware and firmware components. APIs abstract low-level hardware details, allowing developers to control peripherals such as GPIO, timers, communication interfaces, and sensors without directly manipulating registers. This reduces complexity, minimizes errors, and makes firmware code easier to read, maintain, and debug.

**APIs are usually defined using header files with the .h extension, where function declarations, macros, and data types are written. These .h files tell the programmer what functions are available and how to use them. The actual working of the API is implemented in .c files, where the function definitions and hardware control logic are written. Together, the .h and .c files form a complete API for embedded systems.**


**👇Example code of APIs development, .h file**

<img width="370" height="430" alt="apiexamplecode" src="https://github.com/user-attachments/assets/fbd75b23-e4bd-4956-9c47-e75954e8ed5b" />


***
## 3. The main file 

This main.c file represents the application layer of the firmware and demonstrates how a user program interacts with a firmware library using APIs. It includes the GPIO header file to access predefined GPIO functions instead of directly controlling hardware. The application defines pin numbers using macros for better readability and initializes the GPIO pins by configuring one pin as an output (for an LED) and another as an input (for a button). This shows how firmware applications rely on APIs to perform hardware configuration in a simple and structured manner.
The program then uses the GPIO API functions to write data to an output pin and read data from an input pin. By calling these functions, the application controls hardware behavior without needing to know the underlying register-level implementation. This separation between application code and hardware-specific logic improves code clarity, reusability, and maintainability, which is a key principle in embedded firmware development.

**👇Example code of Main, .c file**

<img width="370" height="430" alt="Screenshot from 2026-01-12 22-12-57" src="https://github.com/user-attachments/assets/d94c9f82-9efc-4e3d-a6c0-9f34a81c21a2" />


***
## 4. What I understood from the code?

From this lab, I understood how a simple firmware library is designed and used in an embedded system project. The lab mainly focuses on separating the firmware into three parts: a header file, a source file, and an application file. This structure is commonly followed in real-world firmware development to keep the code clean, reusable, and easy to understand.


**a. GPIO API definition (gpio.h)**

    #ifndef GPIO_H
    #define GPIO_H

    /* Simple GPIO library (simulation) */

    /* GPIO direction definitions */
    #define GPIO_OUTPUT 1
    #define GPIO_INPUT  0

    /* API functions */
    void gpio_init(int pin, int direction);
    void gpio_write(int pin, int value);
    int  gpio_read(int pin);

    #endif

From the gpio.h file, I learned how APIs are defined using header files. This file does not contain any logic but only declares function prototypes, macros, and constants related to GPIO operations. The use of header guards (#ifndef, #define, #endif) prevents multiple inclusion errors. This file acts as an interface or contract, telling the application what functions are available without exposing how they are implemented.


**b. GPIO API implementation (gpio.c)**
 
    #include <stdio.h>
    #include "gpio.h"

    void gpio_init(int pin, int direction)
    {
        if (direction == GPIO_OUTPUT) {
            printf("GPIO %d initialized as OUTPUT\n", pin);
        } else {
            printf("GPIO %d initialized as INPUT\n", pin);
        }
    }

    void gpio_write(int pin, int value)
    {
        printf("GPIO %d write value: %d\n", pin, value);
    }

    int gpio_read(int pin)
    {
        printf("GPIO %d read value\n", pin);
        return 1; // simulated value
    }



The gpio.c file helped me understand how API functions are implemented. Each function such as gpio_init, gpio_write, and gpio_read simulates how GPIO hardware would behave in a real embedded system. Although printf() is used here for simulation, in actual hardware these functions would access memory-mapped registers. This file represents the firmware library layer, which handles hardware-related operations separately from application logic.



**c. Application code (main.c)**

    #include <stdio.h>
    #include "gpio.h" 

    #define LED_PIN 5
    #define BTN_PIN 3

    int main(void)
    {
        printf("Starting firmware application\n");

        gpio_init(LED_PIN, GPIO_OUTPUT);
        gpio_init(BTN_PIN, GPIO_INPUT);

        gpio_write(LED_PIN, 1);
        int button_state = gpio_read(BTN_PIN);
        printf("Button state: %d\n", button_state);
        gpio_write(LED_PIN, 0);
        printf("Firmware application finished\n");

        return 0;
    }

The main.c file shows how an application uses a firmware library through APIs. Instead of directly controlling GPIO hardware, the application calls the GPIO functions defined in the library. The code initializes pins, writes values to an output pin (LED), and reads values from an input pin (button). This demonstrates how application code remains simple and readable by relying on APIs.


***

## 5. How to compile and Run these programs

**Step 1. clone github repository**

    git clone https://github.com/sushilkumar-dev/VSDSquadron-RISC-Intern.git
    cd VSDSquadron-RISC-Intern
    cd Task1_code_files


<img width="480" height="340" alt="1" src="https://github.com/user-attachments/assets/69342395-352d-471d-a820-67f784a4d90c" />

<br>
<br>
<br>
<br>

**Step 2. Build and Run the codes**

    gcc main.c gpio.c -o task1_demo
    ./task1_demo


<img width="480" height="340" alt="2" src="https://github.com/user-attachments/assets/97e41409-8870-43ee-98c9-2b8a8ca14863" />

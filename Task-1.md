# Firmware Foundations & Environment Setup 

## 1. What is a firmware library?

 A firmware library is a collection of reusable low-level software modules written in C or C++ that simplifies interaction with hardware peripherals in embedded systems. It provides standardized APIs to control components like GPIO, timers, communication interfaces, and sensors, allowing developers to focus on application logic instead of direct register handling.

**Block diagram of firmware development**


![Firmware VSDSquadron task1](https://github.com/user-attachments/assets/8fac98e9-2b86-42b0-8821-0f62b376238e)



width="375" height="420"
***

## 2. Why APIs are important in embedded systems?

APIs (Application Programming Interfaces) provide a standardized and structured way to interact with hardware and firmware components. Allowing developers to control peripherals such as GPIO, timers, communication interfaces, and sensors without directly manipulating registers.

**Block diagram of APIs development**



![APIs VSDSquadron task1](https://github.com/user-attachments/assets/8d744cc0-c199-4509-b7a3-fb5492e1fa1a)


***

## 3. What I understood from the code?

The application code calls GPIO functions such as `gpio_init()` and `gpio_write()` using APIs defined in `gpio.h`.
These API calls are implemented in `gpio.c`, which controls the hardware peripherals like GPIO pins.



![example of firmware VSDS](https://github.com/user-attachments/assets/282046d0-d350-47f5-8ef1-a87bbdc2de89)



[click to view.pdf](https://github.com/user-attachments/files/24587278/example.of.firmware.VSDS.pdf)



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

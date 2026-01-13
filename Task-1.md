# Firmware Foundations & Environment Setup 

## 1. What is a firmware library?

 A firmware library is a collection of reusable low-level software modules written in C or C++ that simplifies interaction with hardware peripherals in embedded systems. It provides standardized APIs to control components like GPIO, timers, communication interfaces, and sensors, allowing developers to focus on application logic instead of direct register handling.

**Block diagram of firmware development**


<img width="375" height="420" alt="firmware" src="https://github.com/user-attachments/assets/6a104ef8-bf75-4abe-b6ee-67bc9f99e965" />


***

## 2. Why APIs are important in embedded systems?

APIs (Application Programming Interfaces) provide a standardized and structured way to interact with hardware and firmware components. Allowing developers to control peripherals such as GPIO, timers, communication interfaces, and sensors without directly manipulating registers.

**Block diagram of APIs development**

<img width="337" height="525" alt="apis" src="https://github.com/user-attachments/assets/f9f85c87-26e9-4920-af6e-092e26b02090" />

***

## 3. What I understood from the code?

The application code calls GPIO functions such as `gpio_init()` and `gpio_write()` using APIs defined in `gpio.h`.
These API calls are implemented in `gpio.c`, which controls the hardware peripherals like GPIO pins.

<img width="832" height="678" alt="example" src="https://github.com/user-attachments/assets/670e17f1-1581-4fb6-a2f8-c60fda3c1f24" />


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

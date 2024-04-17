# Smart Toothbrush

# Toothbrush – How to built

## Components needed to manufacture a smart toothbrush

All components that are needed to manufacture a smart toothbrush, e.g. electronics, the PCB boards, or the components for the cases, are listed in the following table:  
**Hardware/ SmartToothbrush_ManufacturingComponents.xlsx**

## **PCB Design** 

The design was created and updated with KiCad (<https://www.kicad.org/>). KiCad is open source and free of charge.  

You can find the latest PCB design, version 2.0, in the following directories: **Hardware/PCB/{Smart Toothbrush**
**Version 2.0_KiCad, Smart Toothbrush Version 2.0_Gerber_files.zip}**. The design is user-friendly, offering pins for each component on the board. This allows for direct soldering of components to the board via pins, simplifying the process and saving time. Additionally, a mounting screw ensures the board's stable position within the toothbrush. For added convenience, the micro SD card slot is easily accessible on the front of the board.


![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/d69c306c-3e8a-4375-8fb1-4a2417f8b266)

## **Ordering new PCBs**

To order new PCBs, we have made good experiences with Aisler (<https://aisler.net/>). If you use KiCad, you can install the AISLER Push for KiCad plugin [https://community.aisler.net/t/aisler-push-for-kicad/](https://community.aisler.net/t/aisler-push-for-kicad/88/1)) to directly push the PCB design from KiCad to Aisler.  Then you PCB design is automatically checked by Aisler to avoid basic design errors. For a more efficient soldering process of the SMD components and the processor to the board, you can order a corresponding **stencil** for precise application of the solder paste.![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/c93a9ce7-ad7c-4034-9d83-bf522d1f4c31)

## **Soldering the SMD components on the board** 
To solder the SMD components on the board, you can use either a Hot Air Soldering Station, a Soldering Station, or a Reflow Oven. 
We used the T-962 Infrared Reflow Oven and solder paste with a melting point of 138℃. Place the stencil over the PCB and apply solder paste with a card such as credit card. After removing the stencil, solder paste should be evenly distributed over all contact surfaces. 
Next, place the processor and the other SMD components on the board. 

|  |  |
|---|---|
| **R_EN** | Resistor, 0603, 10 kOhm |
| **C_EN, C2** | Capacitor, 0805, 100nF |
| **C1** | nothing |



If you use a reflow oven, you should be careful that the buttons do not melt and deform due to the heat. For us, it was better to leave the buttons out and then solder them on manually later.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/7298cfb2-41fd-4d72-929f-c582276bc6d8)
Then, depending on your solder paste, choose a reflow curve. If you use the T-962 infrared reflow oven, then you can use wave 2.
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/ce1f283a-4c72-4712-a19f-e1630c9d2d36) 



## **Soldering all other components on the board** 

First you must desolder the existing pin sockets from some components:

- **RTC** preparation: Desolder the battery and the pin socket of the  RTC:
- **SD-card reader** preparation: Desolder the pin socket of the SD card Then solder all components on the PCB
- TODO: Document this with the new design!
## **Troubleshooting in the electronics** 
- TODO: frequent problems with the toothbrush and how to solve them!
- Multimeter: Pictures how it could be used and how to solve problems
  with it!
## **Editing the design of the case**

- If you want to make changes to the case, you can use the Fusion-360  software (<https://www.autodesk.de/products/fusion-360>). There is a  free limited home-based, non-commercial personal edition or a student  license available.
- Then export the changed files as **.stl files**.
## **Printing the outer case**
- Resin printing is necessary for the outer shell because it needs to be  fully disinfect able and hygienic. Only the resin print then leads to  a smooth surface of the outer case.
- For the preparation of the files for printing you can use Chitubox, a  Resin 3D Printing Slicer software  (<https://www.chitubox.com/en/index>)
- In the following we use an **ELEGOO Mars Resin 3D Printer**

Use the Elegoo mars printer for the outer shell. Best results were achieved with the **Elegoo rapid Resin in white** (27€ 1Kg [Elegoo Rapid Resin on Amazon](https://www.amazon.de/ELEGOO-405nm-Rapid-Drucker-Photopolymer/dp/B07Z97BCSL/ref=sr_1_7?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=rapid%2Bresin&qid=1657532133&sr=8-7&th=1)).
The settings are already in the respective SLA files.
*(Hardware/CAD/SLA_Elegoo_Mars_Printer_files/{Cover_final_SLA_5covers.cbddlp,Shell_final_SLA_4shells.cbddlp}).* Make sure to stick to the orientation, because the surface in the back will be smoother this way. This is important for correct sealing with the O-ring.
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/8c0776e8-c750-48ac-a455-19a01a9244ed)

The Cover can also be printed in SLA, make sure to be gently when removing it from the print plate, because it breaks easily.
- **Important**: To avoid possible damage to the LCD screen of the  printer, always check that there is no leftover material on the bottom  of the display before the build plate is lowered. This is particularly important if printing is started a second time and there may be  support material at the bottom.
> Steps to manufacture the shell and cover
- Clean the build plate and the resin tank with isopropanol
- Fill in the resin and start printing. Printing the cover takes around 20 minutes
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/23b48635-72f6-426f-b064-e4995240f2b3)

- Then carefully remove the cover from the build plate
- Then use the ELEGOO Mercury Wash Station to wash and clean the print.  2 to 3 minutes are enough. Otherwise, simply use a box filled with isopropanol.
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/a600a2bf-69a8-4709-9de8-206d43d9bc4a)

Next, wait until the model is dry and check that it is clean
-  Finally use an Elegoo  Mercury cure station. For us, **5 minutes** worked quite well. It´s  important to use the right curing time so that the print is solid but not porous and bridging.
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/5182b4bd-5e21-4385-b8cc-02376b60915c)


- Finally, you receive the final print:
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/07a84639-8b78-4adc-9c98-d1b53ff152a6)
- Printing the shell takes around 16 hours!
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/2c68159e-c4f1-46bf-a8ef-769c42ed4212)

- To ensure that there is enough resin in the printer, it is important  to check the fill level after approx. 5-6 hours and refill if  necessary. For us, topping up once after approx. 5-6 hours worked well, as we preferred to fill the tank to the top, even if in the end not all Resin was needed!
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/77ddfe1f-7816-4bf1-962b-5d600977b1c9)

- When refilling, we highly recommend to not stop the printing, but carefully filling the resin while printing to avoid any to avoid cracks and unnecessary edges. Then again, an Eleoo Mercury cure station for 5 minutes worked quite well.
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/b76f51c0-94c9-49d0-b3bf-51cc6aefc0b6)

## **Printing the inner component**

The inner part is printed with the Ultimaker. To generate the files for the printing process, the Ultimaker Cura software can be used <https://ultimaker.com/software/ultimaker-cura/>

To print the inner component, Import the STL file and use the standard settings but adapt the **layer height** to **0.06mm.** If the print fails, first check that you set the correct layer height! For us, a **layer height** of **0.06mm** worked quite well! Additionally, you can change the **Build Plate Adhesion** to **Skirt**. Skirt only prints a line around the model but does not print a connection to the model, which saves filament.
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/36f97b6b-f111-40aa-9227-87c7468df42f)

- **The filament pla white (1613)** worked well
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/bba019fa-c04a-4d3d-9825-5456d3c58773)

## **Assembling the toothbrush**

- Use 2 component glue to connect the cover and the inner case together.
- Use either 2 component or fast glue to secure the threads from the inside into the holes from the outer case (little bit tricky).
- Cut off the first part of the ARONAL toothbrush and use two-component glue to secure it in the case.
# **Software**
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/ccfd58aa-b9e9-4151-91bc-18b9b3b81536)

# **Toothbrush – How to use**

How to Connect the board to the Arduino IDE:
- Install the ESP32 board: Tools/Board/Board Manager
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/1b351cac-74c3-40c1-a265-134376f9b665)

- Install all other required libraries:  Library Manager: SD, Adafruit BusIO, Preferences, RTClib, SparkFun  LSM6Ds3 Breakout

- Select the Board: Tools/Board/Board: “ESP32 Dev Module"/esp32/ESP32 Dev  Module
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/4252e79f-3e41-42a0-9edf-6a48163287e4)

- While flashing the code, check the **Output** if everything works as  expected
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/e50d0871-9328-495c-97f8-56083434bf05)

- Select the correct **baud rate**: In the code, a baud rate of 115200 is set (Serial.begin(115200);). Therefore, the same baud rate must be set in the **Serial Monitor**:
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/5c468697-4008-485a-8600-c09853e34ad7)

Before and while connecting the board to the computer **keep pressing the right button** on the board. Once the serial adapter is plugged in and the cable connected via USB stop pressing. Select the correct Port, now you can flash code via the Upload button in the Arduino IDE. Thenyou can use the serial monitor to see what’s happening.

To Restart the ESP32 after flashing code, press the left button.

*Important: Some of the **Lsm6ds3 IMUs** are a slightly different version. It’s not possible to see which one it is on the IMU. Within the code there is a serial print, telling which version it is. I treads out the “who am I “register. **106 is the LSM6ds3-c**, **105 the LSM6ds3**. Everything is working the same way except the **TAP_CFG1 register**, that must be set correctly! You must therefore manually comment/uncomment the correct lines in the* “**final sequence**” *code file!*

**Steps before using the device:**

1.  Flash the “**erase_flash**” code to reset the counter to 0

    1.  Before and while connecting the board to the computer keep pressing the right button on the board.

    2.  Flash the “**erase_flash**” code via the Upload button in the Arduino IDE

    3.  Restart the board via pressing the left button and use the serial monitor to see if it worked:
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/51e137b6-90f9-4578-82f1-ba6d0c34f994)

2.  Close the Arduino IDE and disconnect the board from the computer by unplugging the USB connection

3.  Insert the micro-SD card

4.  Flash the “**final sequence**” code to the board

    1.  Before and while connecting the board to the computer keep pressing the right button on the board.

    2.  Make sure the correct board is selected for the **TAP_CFG1 register**

    3.  Flash the “**final sequence**” code via the Upload button in the Arduino IDE

5.  Insert battery (flashing the code does not work when it is already installed before)

6.  Restart the board via pressing the left button and use the serial monitor to see if it worked:
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/6b4cd9de-d5fd-49b4-9df8-dc2684ac3dd0)

7.  Disconnect the serial adapter and put the board in the case

8.  Use tape to secure both the board and the battery in place.

    1.  Make sure it is tight, so both cannot move -\> otherwise loss of power supply could occur.

    2.  Make sure the SD card adapter is not sticking out -\> if it sticks out It can block the case inside and it’s hard to get the inner case out again.
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/c49d6fcc-4786-460d-b417-5e7e38852075)

9.  Insert the O-ring and screws

# **Current Issues/room for improvement:**

1.  Cr123a battery is not rechargeable. Costs around 1€ each time and lot of waste.

    1.  Use rechargeable solutions:

        1.  Voltage range: 3.3v-2.8V

        2.  Either Lifepo directly or other battery with voltage
            regulator
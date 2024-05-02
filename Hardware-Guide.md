# Components Needed to Manufacture a Smart Toothbrush
## Electronic Components for Assembling the PCB

| Reference on the Board | Notes | Footprint | Quantity | Shop Description | Shop Item No. | Costs per Unit in EUR | Shop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U1 | ESP32-WROOM-32 Processor | ESP32-WROOM-32 | 1 | WIFI-SMD-Modul, ESP32-D0WD-V3, 4 MB SPI, 3,3 V, 18 x 25,5 x 3,1 | ESP32WROOM32E | 3.6 | [Link](https://www.reichelt.de/wifi-smd-modul-esp32-d0wd-v3-4-mb-spi-3-3-v-18-x-25-5-x-3-1-esp32wroom32e-p300024.html?&nbc=1) |
| RTC | Real-Time-Clock unit | PinSocket_1x05_P2.54mm_Vertical | 1 | Raspberry Pi - Real-Time-Clock-Modul (RTC), DS3231SN | RPI RTC CLOCK | 4.6 | [Link](https://www.reichelt.de/raspberry-pi-real-time-clock-modul-rtc-ds3231-rpi-rtc-clock-p224214.html?&nbc=1)|
| USB | USB input pin socket of the board | PinSocket_1x05_P2.54mm_Vertical | 1 | Präzisionsbuchsenleiste, gewinkelt, RM 2,54, 20-polig | W+P 154-020-1 | 2.25 | [Link](https://www.reichelt.de/praezisionsbuchsenleiste-gewinkelt-rm-2-54-20-polig-w-p-154-020-1-p330900.html?&nbc=1)|
| R_EN | SMD Resistor, 10K | R_0603_1608Metric_Pad0.98x0.95mm_HandSolder | 1 | SMD-Widerstand, 0603, 10 kOhm, 100 mW, 1% | SMD-0603 10K | 0.02 | [Link](https://www.reichelt.de/smd-widerstand-0603-10-kohm-100-mw-1--smd-0603-10k-p89442.html?&nbc=1)|
| C_EN, C2 | SMD capacitors, 0.1uF | C_0805_2012Metric_Pad1.18x1.45mm_HandSolder | 2 | Vielschicht-Kerko, 100nF, 50V, 125°C | KEM X7R0805 100N | 0.03 | [Link](https://www.reichelt.de/vielschicht-kerko-100nf-50v-125-c-kem-x7r0805-100n-p207073.html?&nbc=1)|
| C1 | SMD capacitors, 10uF | C_0805_2012Metric_Pad1.18x1.45mm_HandSolder | 1 | Vielschicht-Kerko, 10µF, 10V, 85°C | KEM X5R0805 10U | 0.14 | [Link](https://www.reichelt.de/vielschicht-kerko-10-f-10v-85-c-kem-x5r0805-10u-p207089.html?&nbc=1)|
| T3, GND | through-hole resistor, 8.2K from T3 to GND | PinSocket_1x01_P2.54mm_Vertical, PinSocket_1x02_P2.54mm_Vertical | 1 | Widerstand, Metallschicht, 8,20 kOhm, 0207, 0,6 W, 1% | METALL 8,20K | 0.07 | [Link](https://www.reichelt.de/widerstand-metallschicht-8-20-kohm-0207-0-6-w-1--metall-8-20k-p11984.html?&nbc=1)|
| SD_card | SD Breakout Board | PinSocket_1x06_P2.54mm_Vertical | 1 | Micro SD Breakout Board 3,3V 6Pin für SD/TF Karte Compatible with Arduino | CP09009 | 1.19 | [Link](https://eckstein-shop.de/MicroSDBreakoutBoardfC3BCrSD2FTFKartefC3BCrArduino32C3V6Pin) |
| SW_EN_btn, SW_Boot_btn | Buttons | SW_Push_1P1T_NO_6x6mm_H9.5mm | 1 | 10 Stk. 6x6x6mm DIP-4 mini Drucktaster Eingabetaster AC 250V DC 12V 50mA | ZB04002 | 1.19 | [Link](https://eckstein-shop.de/10Stk6x6x6mmDIP-4miniDrucktasterEingabetasterAC250VDC12V50mA) |
| IMU | Inertial Measurement Unit (IMU) | PinSocket_1x04_P2.54mm_Vertical | 1 | GY-LSM6DS3 6-Wege-Modul  Stöße, Neigungen, Bewegungen, Taps, Schritte, Temperatur messen | 604811 | 2.58 | [Link](https://www.christians-shop.de/GY-LSM6DS3-6-Wege-Modul-Stoesse-Neigungen-Bewegungen-Taps-Schritte-Temperatur-messen) |


## Additional Components for Assembling the Smart Toothbrush

| **Notes** | **Quantity** | **Shop Description** | **Shop Item No.** | **Costs per Unit in EUR** | **Shop** |
| --- | --- | --- | --- | --- | --- |
| PCB Boards | 1 | PCB 2L, HASL, 8BD | AIS-109 | 2,6 | [Link](https://aisler.net/)|
| Stellar Stencil for the PCBs | 1 | Stencil, 100µm | AIS-103 | 6.69 | [Link](https://aisler.net/)|
| Low-temp solder paste | 1 | BEEYUIHF bleifreies Lötpaste, Sn42 Bi58 Spritzenlötpaste Flussmittel, bleifrei Lötflussmittel-Zinnpaste, Niedrige Temperatur 138 Grad, für BGA SMT Lötzinn (1.05oz/30g) | B0BLNJMTRF | 12.99 | [Link](https://www.amazon.de/BEEYUIHF-bleifreies-Spritzenl%C3%B6tpaste-Flussmittel-L%C3%B6tflussmittel-Zinnpaste/dp/B0BLNJMTRF/ref=sr_1_3?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1VW317SGNN8N0&dib=eyJ2IjoiMSJ9.z0LMat8zzr4Vh9HuMqw4x6DiU_66NOzU4Z5cyDqByct1VcGrAPaLRkVo3Qtp5HKqyxLO4HTYM29e6NfV8FnhhcjfYF9rcfYWq6-u88kDGid37Sf3vL0AVhECPKzRgTeY5FjElIBw-Pyly-vvFW6qBvAwljeJk-V52uQkUXiV7C8MqzFpshSOIdAbGH0MeIpGHH_CSq-pCaCGB4yedQz2IVQ7cBZQwq1xWaj_KmQM8HM.-OGEUGfAT9M1ctHjzOCh8kOgYQvKVitAmNm238Mw7kI&dib_tag=se&keywords=BEEYUIHF+bleifreies+L%C3%B6tpaste%2C+Sn42+Bi58+Spritzenl%C3%B6tpaste+Flussmittel%2C+bleifrei+L%C3%B6tflussmittel-Zinnpaste%2C+Niedrige+Temperatur+138+Grad%2C+f%C3%BCr+BGA+SMT+L%C3%B6tzinn+%281.05oz%2F30g%29&qid=1713870767&sprefix=beeyuihf+bleifreies+l%C3%B6tpaste+sn42+bi58+spritzenl%C3%B6tpaste+flussmittel+bleifrei+l%C3%B6tflussmittel-zinnpaste+niedrige+temperatur+138+grad+f%C3%BCr+bga+smt+l%C3%B6tzinn+1.05oz%2F30g+%2Caps%2C90&sr=8-3)|
| AAA battery springs | 1 | sourcing map 20Set Batterie Federplatte AAA Feder Kontakt Vernickelt 10mmx9mm | B0B1HKP324 | 6.99 | [Link](https://www.amazon.de/gp/product/B0B1HKP324/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)|
| Insulated copper wire | 1 | LITZE RT Kupferlitze isoliert, 10 m, 1 x 0,14 mm², rot | LITZE RT | 0.93 | [Link](https://www.reichelt.de/kupferlitze-isoliert-10-m-1-x-0-14-mm-rot-litze-rt-p10297.html?search=LITZE+RT+Kupferlitze+isoliert%2C+10+m%2C+1+x+0%2C14+mm%C2%B2%2C+rot)|
| High-performance lithium batteries | 1 | Kraftmax 10er Pack CR123 / CR123A Lithium Hochleistungs- Batterie für professionelle Anwendungen | | 14.94 | [Link](https://kraftmax.eu/bestseller/2033/kraftmax-10er-pack-cr123/cr123a-lithium-hochleistungs-batterie-fuer-professionelle-anwendungen?utm_referrer=https%3A%2F%2Fwww.google.com%2F)|
| USB to TTL Serial converter | 1 | FTDI Adapter FT232RL USB zu TTL Serial 3,3V und 5V für Arduino PRO Mini | 272300614420 | 1.67 | [Link](https://www.ebay.de/itm/272300614420?itmmeta=01HW5EXX2DMQZJSW2VAHENWB0X&hash=item3f6661a314:g:-48AAOSwgmFh2V~j&itmprp=enc%3AAQAJAAABIMYj8vXNOnTitqUdBeZ8YPPIUHKVXEE6AYJ%2BXHZwW61JY6AYfRbhXuWSQDF6yOTt06OgFjZXlF2i3v62T9fJYVCkuWZkC39xe599a6vZk1bc8mFLuYPnQQMg3rh32W5SrqPx5%2FQYubPU5066gUvawNsUKk2uyCZ4k0en1wB3S2iTMPrcwHrcFkwxtPcYkIcC%2BMwx88Xv%2FozLGNNnzu5wQsTs2NcH8FDLCO%2FiPpZbyO1q4GxGNlqzAXuy1l6D04iyqQ5apoAmbi%2B36x%2FruUw7Oalv9pSI78r0hCU%2BwF5%2BEm5atzrcozS0R85Ti133f4fjdTBe0eqVXbDb7dAIAiefmo3Q2qgFWqxJqQQ7xKWmn90TN174B7rnDhXn9mCHyrjfrg%3D%3D%7Ctkp%3ABFBMrtH3ruFj)|
| USB 2.0 A to Mini B cable | 1 | USB 2.0 Kabel, A Stecker auf Mini B Stecker, 0,3 m | GC 3310-AM03 | 1.3 | [Link](https://www.reichelt.de/usb-2-0-kabel-a-stecker-auf-mini-b-stecker-0-3-m-gc-3310-am03-p202274.html?&trstct=pos_0&nbc=1)|
| White PLA filament, 750g | 1 | ULTIMAKER 74579 PLA Filament - M0751 weiß - 750 g | ULTIMAKER 74579 | 41.65 | [Link](https://www.reichelt.de/pla-filament-m0751-weiss-750-g-ultimaker-74579-p188518.html?&trstct=pos_0&nbc=1)|
| Rapid photopolymer resin, 1000g | 1 | ELEGOO 3D Drucker LCD UV Resin, 405nm Rapid Photopolymer Resin für LCD/DLP 3D Drucker Photopolymer Harz, 1000g Weiß | B08PBWMCXZ | 29.99 | [Link](https://www.amazon.de/gp/product/B08PBWMCXZ/ref=ppx_yo_dt_b_asin_title_o00_s01?ie=UTF8&th=1)|
| Toothbrush with replaceable heads | 1 | aronal - Zahnbürste öko-dent mit Aufsteckbürsten mittel, 1 St | 1539461 | 3.95 | [Link](https://www.dm.de/aronal-zahnbuerste-oeko-dent-mit-aufsteckbuersten-mittel-p8718951168480.html)|
| Methacrylate adhesive | 1 | Methacrylatkleber, Multi Power 3, milchig weiß / gelb, flüssig | GLUE MP111 | 5.6 | [Link](https://www.reichelt.de/methacrylatkleber-multi-power-3-milchig-weiss-gelb-fluessig--glue-mp111-p98451.html?&nbc=1)|
| 28 x 1 mm NBR 70 O-ring | 1 | Dichtring / O-Ring 28 x 1 mm NBR 70 | 451011 | 1.36 | [Link](https://www.diehr-rabenstein.de/Dichtring-O-Ring-28-x-1-mm-NBR-70/451011)|
| M3 x 1/4 inch PC screws | 1 | PC Schrauben M3 x 1/4 Zoll, 50 Stück | ST SCREWM3 | 5 | [Link](https://www.reichelt.de/pc-schrauben-m3-x-1-4-zoll-50-stueck-st-screwm3-p190896.html?&nbc=1)|
| M3 x 16 mm flat countersunk screws | 1 | Flach-Senkkopfschrauben, Edelstahl A2, PZD, M3, 16 mm, 100 Stück | SKS-E M3X16-100 | 6.99 | [Link](https://www.reichelt.de/flach-senkkopfschrauben-edelstahl-a2-pzd-m3-16-mm-100-stueck-sks-e-m3x16-100-p72619.html?&trstct=pos_0&nbc=1)|
| M3x5.7 thread inserts for 3D printing | 1 | 3D Druck, Gewindeeinsätze, M3x5,7, 100 Stück | RX-M3X5,7 | 8.99 | [Link](https://www.reichelt.de/3d-druck-gewindeeinsaetze-m3x5-7-100-stueck-rx-m3x5-7-p332213.html?&trstct=pos_0&nbc=1)|
| Tape | 1 | tesafilm® invisible, 10 m x 19 mm, 1 Rolle | TESA 57335 | 1.45 | [Link](https://www.reichelt.de/tesafilm-invisible-10-m-x-19-mm-1-rolle-tesa-57335-p105280.html?search=TESA+57335%2C)|
| MicroSDHC memory card | 1 | MicroSDHC-Speicherkarte 4GB, Intenso | INTENSO MSDHC4G | 2.99 | [Link](https://www.reichelt.de/index.html?ACTION=446&LA=3&nbc=1&q=intenso%20msdhc4g)|


## **PCB Design** 

The design was created with KiCad (<https://www.kicad.org/>). KiCad is open source and free of charge.  

You can find the latest PCB design, version 2.0, in the following directories: hardware/PCB_design/{[smart_toothbrush_version_2.0_KiCad](https://github.com/mad-lab-fau/smart-toothbrush/tree/main/hardware/PCB_design/smart_toothbrush_version_2.0_KiCad), [smart_toothbrush_version_2.0_Gerber_files.zip](https://github.com/mad-lab-fau/smart-toothbrush/blob/main/hardware/PCB_design/smart_toothbrush_version_2.0_Gerber_files.zip)}. The design is user-friendly, offering pins for each component on the board. This allows for direct soldering of components to the board via pins, simplifying the process and saving time. Additionally, a mounting screw ensures the board's stable position within the toothbrush. For added convenience, the microSD card slot is easily accessible on the front of the board.


![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/d69c306c-3e8a-4375-8fb1-4a2417f8b266)

## **Ordering New PCBs**

To order new PCBs, we have had good experiences with Aisler (<https://aisler.net/>). If you use KiCad, you can install the AISLER Push for KiCad plugin ([https://community.aisler.net/t/aisler-push-for-kicad/](https://community.aisler.net/t/aisler-push-for-kicad/88/1)) to directly push the PCB design from KiCad to Aisler.  Then, your PCB design is automatically checked by Aisler to avoid basic design errors. For a more efficient soldering process of the SMD components and the processor to the board, you can order a corresponding **stencil** for precise application of the solder paste.![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/c93a9ce7-ad7c-4034-9d83-bf522d1f4c31)

## **Soldering the SMD Components on the Board** 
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



## **Soldering All Other Components on the Board** 
### Buttons 
- Start with the buttons, flatten the legs and then cut them off as shown in the picture.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/40e19b00-2569-4971-8fe6-dfdf2c332e3e)

- Then, solder the two buttons to the corresponding pads.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/677e0cdb-f6b7-4532-82e6-4d2d03d21852)

### Angled Connector Block
- Next, position and solder the angled connector block with 5 pins on the board. It is required for the USB connection.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/5df34161-2586-4678-8c2b-04631ca84551)

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/2685c174-d749-4f00-925b-adba853d1f0a)

### Resistor 
- Then,  take the resistor with 8.20 kOhm and solder it between the T3 and the GND connection on the front of the PCB and clip off the connection wires from the resistor.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/d7260aa1-e38f-4db4-99b0-7a200814177c)

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/b632a416-2e65-4729-b379-c80bb4165fd2)

### IMU 
- Then, solder the IMU GY-LSM6DS3 to the PCB as follows on the back of the PCB. 
- Adapt the existing pin headers to accommodate configurations of 1 x 1 pin and 1 x 4 pins and then set the pins as shown in the table and in the pictures to connect the IMU to the PCB. 


![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/29644fea-36b8-4ba2-b622-ff518876e749)


|      |     |
|------|-----|
|      | 3V3 |
|      | GND |
| INT1 | SCL |
|      | SDA |

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/9a9e04b3-b06e-4d05-b7be-dfc52dca058e)

- Then, solder the pins on the front to the PCB and the pins on the back to the IMU. 

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/8e3cf7ec-f5e5-4c66-97ac-f6d1d67291e2)

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/e32b5bdb-e6e0-4eee-a5f4-7e71f289c6ec)

### RTC 
- Next, solder the Real-Time-Clock-Module (RTC), DS3231SN on the PCB. 

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/036261d7-aab1-4bef-b579-14181396c54f)

- First, desolder the yellow battery on the back and remove the black pin socket. 
- To avoid damaging the RTC, remove the leg of each pin, e.g., with a side cutter, by simply cutting off one leg. At first, it might seem strange, but with this approach, there's no need to remove and then re-solder new pins onto the RTC. This is beneficial because re-soldering can often cause issues such as cold solder joints or even damage to the component.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/ea5d06c9-a284-413d-8f26-fc3b33be0d76)

- Then position the RTC on the back of the board and use the available holes on the board to insert the legs of the RTC.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/d58252aa-9335-45eb-bdaf-f097a6b6493b)

- Then solder the legs of the RTC to the board on the front side. 

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/77fa4603-90c9-44df-94c3-e7274e37b27c)

### Micro SD Breakout Board
- Next, solder the Micro SD Breakout Board on the PCB. We use the pins of the Micro SD Breakout Board directly for this, although they are still pointing in the wrong direction. To do this, simply heat the solder with a soldering iron and then push the pins to the other side. 

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/7187d04f-b30b-4310-ab1f-1d5c823c174d)

- Then remove the plastic spacer and solder the pins from above and below to the Micro SD Breakout Board.  

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/9b8e8937-bc96-4e5b-9e9f-786f5a15bd49)
 

- The Micro SD Breakout Board should be aligned parallell to the circuit board so that it fits well in the outer shell later on. 



![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/3bc9970e-71ba-425a-8c08-74346a39f7af)

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/2bead81a-e15f-4a38-8d7e-12474e25cbe6)

### Cables 
- Finally, connect the 3V and GND holes on the circuit board to the battery contacts using cables.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/1dab5c3b-b772-43de-b239-c1165bf5b3ee)


## **Troubleshooting in the Electronics** 
- Cold solder joints or other connections that have not been soldered correctly can be checked with a multimeter. Simply look at the circuit diagram and check the connections with a multimeter.
- Also check the connections from the pads of the PCB to the pads of the processor, as sometimes not all the pads of the processor are soldered to the PCB with the solder paste. In this case, simply re-solder manually with solder and check for a connection. 

## **Editing the Design of the Case**

- If you want to make changes to the case, you can use the Fusion-360  software (<https://www.autodesk.de/products/fusion-360>). There is a  free limited home-based, non-commercial personal edition or a student  license available.
- Then export the changed files as **.stl files**.
## **Printing the Cover and Outer Case**
- Resin printing is necessary for the cover and outer shell because it needs to be  fully disinfectable and hygienic. Only the resin print then leads to  a smooth surface of the outer case.
- For the preparation of the files for printing, you can use Chitubox, a  Resin 3D Printing Slicer software  (<https://www.chitubox.com/en/index>). There is a basic free version of Chitubox available: CHITUBOX Basic is a free 3D printing software (slicer) that slices and converts 3D mesh files into printable files.
- In the following we use an **ELEGOO Mars Resin 3D Printer**.

Use the Elegoo Mars printer for the outer shell. Best results were achieved with the **Elegoo rapid Resin in white**.
We used the following print settings: 


| Exposure Time (s) | Lift Distance (mm) |  Lift Speed (mm/min) |  Bottom Exposure Time (s) | Layer Height (mm) | Retract Speed (mm/min) |
|-------------------|--------------------|----------------------|----------------------|-------------------|------------------------|
| 8                 | 5                  | 100                  | 60                   | 0.035             | 150                    |


![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/8c0776e8-c750-48ac-a455-19a01a9244ed)

 Make sure to stick to the orientation, because the surface in the back will be smoother this way. This is important for correct sealing with the O-ring.
- **Important**: To avoid possible damage to the LCD screen of the  printer, always check that there is no leftover material on the bottom  of the display before the build plate is lowered. This is particularly important if printing is started a second time and there may be  support material at the bottom.
- Before each print: Clean the build plate and the resin tank with isopropanol.


### Printing the Cover 
- Fill in the resin and start printing. Printing the cover takes around 20 minutes.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/23b48635-72f6-426f-b064-e4995240f2b3)

- Make sure to be gentle when removing it from the print plate, because it breaks easily.
- Then use the ELEGOO Mercury Wash Station to wash and clean the print.  Two to three minutes are enough. Otherwise, simply use a box filled with isopropanol.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/a600a2bf-69a8-4709-9de8-206d43d9bc4a)

- Next, wait until the model is dry and check that it is clean.
- Finally use an Elegoo  Mercury cure station. For us, **5 minutes** worked quite well. It´s  important to use the right curing time so that the print is solid but not porous and bridging.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/d49b317d-de41-45af-8e61-118c8b056104)

- Finally, you receive the following covers:

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/07a84639-8b78-4adc-9c98-d1b53ff152a6)

### Printing the Outer Shell 
- Printing the shell takes around 16 hours!

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/2c68159e-c4f1-46bf-a8ef-769c42ed4212)

- To ensure that there is enough resin in the printer, it is important  to check the fill level after approx. 5-6 hours and refill if  necessary. For us, topping up once after approx. 5-6 hours worked well, as we preferred to fill the tank to the top, even if in the end not all resin was needed!
- When refilling, we highly recommend to not stop the printing, but carefully filling the resin while printing to avoid any cracks and unnecessary edges. 

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/64a7f6ff-e627-4d2b-89c3-34302d89e5e1)

- Then again, an Elegoo Mercury cure station for **5 minutes** worked quite well.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/34f1a277-f458-42d2-82b1-8df13a535b56)

- Result: 

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/b76f51c0-94c9-49d0-b3bf-51cc6aefc0b6)

## **Printing the Inner Component**

- We printed the inner part with the Ultimaker 3D printer. To generate the files for the printing process, the Ultimaker Cura software can be used <https://ultimaker.com/software/ultimaker-cura/>.
- Next, we use an **Ultimaker 2+ 3D Printer** and the Ultimaker Cura software.
- To print the inner component, Import the STL file and use the standard settings with a **layer height** of **0.06mm.** If the print fails, first check that you set the correct layer height! For us, a **layer height** of **0.06mm** worked quite well! Additionally, you can set the **Build Plate Adhesion** to **brim**, which worked quite well for us. 

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/4f3d6032-8bcf-4131-b53f-d493b9c37079)

- We used the filament **pla white (1613)**. 
- Printing each inner cover takes around two and a half hours.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/0352cbd5-ef38-4e9d-a9cb-aa1ec62e8e89)


## **Assembling the Toothbrush**
### Toothbrush and Outer Shell 
- Take the Aronal toothbrush and cut off about 1.6 cm from the upper part of the toothbrush.
- You can use a simple hand saw and a file to remove any excess material so that the piece fits into the hole of the outer case of the toothbrush.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/0af3c304-9e66-4c19-8331-1580176adc72)
![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/5e74f651-5ded-41fb-ada7-5442c082837b)

- Use two-component glue to glue the piece into the hole of the outer case of the toothbrush.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/2273e3da-90d9-42d4-8b31-d2d84593a614)

- Use either two-component or fast-drying glue to secure the threads from the inside into the holes of the outer case (this can be a bit tricky).

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/d3cafd52-9960-4522-ad38-b9e700345dc5)

### Inner Case and Cover
- Take the thread and insert it into the hole.
- Next, use the screw to mount the board in the inner case.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/ac20aecc-43e9-4424-a346-cb2804537389)

- Then glue the cover and the inner case together.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/b44c5920-11d9-4161-ac02-d9619590b3fe)

- Place the O-ring on the cover as shown in the picture.

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/68fa3478-84ec-41e0-932c-212fe631e2b5)

- You can now insert the inner case into the outer case and secure it with the screws (M3, 16 mm). 
- Now the smart toothbrush is complete.  

![image](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/fb26617d-9587-4baa-a1b9-28ad54491eb5)








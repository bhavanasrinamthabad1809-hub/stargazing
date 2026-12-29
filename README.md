## STARGAZING

## Why I made this

I'm a huge procrastinator, and phone alarms and to-do apps don't work on me because I just swipe them away or avoid opening them. So I made a device to help me kill my procrastination. It's a real object on my desk that I can't swipe away.

## What it does

It has three buttons: Start, Done, and Not Done. It already has my tasks loaded into it, each with a start time and a deadline. When the start time hits, the buzzer goes off to remind me. At the deadline a siren goes off, and if I press Done I get a star in my little night sky. I don't type the tasks on the device itself, I write them from my phone over Wi-Fi, and no app is needed.

## How it works

When the time hits the start time, the buzzer keeps beeping until I press Start. If I don't press any button for 10 minutes, it counts the task as missed and moves on to the next one. I used KiCad to design the PCB and Onshape to make the case, and every part is linked in the BOM. It's connected to an RTC module with a coin battery, so it doesn't depend only on the firmware for timing. Even with the power off, it keeps accurate time.


## editable source onshape link 

 | [Link](https://cad.onshape.com/documents/f7453b3a09b8e65a28cb010f/w/930dc7c20bf144783d026267/e/1c24941507008d01d61bd51d) |



###  pcb
schematic for my pcb 
<img width="1920" height="1080" alt="Screenshot 2026-11-01 214705" src="https://github.com/user-attachments/assets/2ae9ec5c-d95f-4f67-9c3d-0795be7e12a1" />

pcb 
<img width="1920" height="1080" alt="Screenshot 2026-11-01 214755" src="https://github.com/user-attachments/assets/b4fe2c5b-f856-4b13-b285-f639c57abf4b" />

update moved pcb to edge 

3d model of my pcb
<img width="1920" height="1080" alt="Screenshot 2026-11-01 234520" src="https://github.com/user-attachments/assets/35305021-4898-4b6a-9e5a-dfaaae265709" />



## How the firmware works

The code is written in Arduino C++ 


**cad time:**:
bottom case 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/51da6545-f9c7-4d8c-bc59-7cde9270a3f5" />

different view 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ac3dd679-c100-449a-93e4-cc475e0d090d" />

with pcb view

<img width="1496" height="732" alt="image" src="https://github.com/user-attachments/assets/89469e6b-856c-424e-835b-a04203da65d7" />

top case 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2052f48a-dbd4-4e41-8827-fe78429ef090" />

top view 

<img width="1327" height="760" alt="image" src="https://github.com/user-attachments/assets/0e31833a-5cc0-4c74-a3c3-bad047d92b30" />


top back side view 

<img width="1401" height="767" alt="image" src="https://github.com/user-attachments/assets/0487fef6-dc53-46e4-8db9-6c0210b98436" />

full box view 

<img width="1347" height="650" alt="image" src="https://github.com/user-attachments/assets/86f19fb4-1dd8-4a1f-b5d1-2cb6ebb3b982" />


## Assembly guide 

i will not solder the switches(keycaps) i am planning to glue it to the enclosure on top .


## bill of materials 

| Component    | Quantity | Description         | Source                       | Price |
| ------------ | -------: | ------------------- | ---------------------------- | ----: |
| ESP32-C3 supermini    |        1 | Microcontroller     | [link](https://www.amazon.in/ESP32-Mini-Development-Board-Compatibility/dp/B0GQC8T6HV/ref=sr_1_8?crid=1YXDR902MUSIG&dib=eyJ2IjoiMSJ9.sGPT0TLrTVc4fjCA5M25kfKz9ewU1R1wIuoBckeM0x8HEPyzj9XwnklifiFo_89Bbb9mzE4WWo2DGeTRlLvV83Cb8s-klzuzTJVASNJNhv7Nqps-rZ-4lXOy6xMqxsJsVY7faohUpmPXMVEaXuAB03q0ysA6oRApeUPT93Cd3TyWsNSXOMPB1vQdJxj7mprZZuFzUoUwf0fJYcKTRnwLri9shof3BKq_yP47YysvE1c.27zLobKgGvnCgzQQ009P8C8V5wGSJ3_S2HBPNDYdVg8&dib_tag=se&keywords=esp32-c3+supermini&qid=1793557862&sprefix=esp32-c%2Caps%2C314&sr=8-8) | $4.21 |
| OLED Display |        1 | Small display       | [link](https://www.amazon.in/gp/product/B07Q7VZ716/ref=sw_img_1?smid=&psc=1) |$3.16 |
| 10K Resistor |        1 | Pull-up resistor    | [link](https://robocraze.com/products/10k-resistor-pack-of-10) | $1|
| switches  |        3 | User input buttons  | [link](https://www.amazon.in/gp/product/B0D9NGL25F/ref=ox_sc_act_title_6?smid=AJ6SIZC8YQDZX&psc=1) | $3.25 |
|  buzzer |        1 | alarm  | [link](https://robu.in/product/1-month-warranty-1248/) | $0.53 |
| PCB          |        1 | Custom-designed PCB | [link](https://robu.in/)  | $9.67 |
| coin  battery | 1 | to work without the connection  | [Link](https://www.amazon.in/Microusb-Compatible-LIR2032-Rechargeable-Lithium/dp/B0DVCFHYPP/ref=pd_ci_mcx_mh_mcx_views_0_image?pd_rd_w=3fkGF&content-id=amzn1.sym.e8c4e9fa-b01e-4fcd-baf4-e39b1f74d04d%3Aamzn1.symc.30e3dbb4-8dd8-4bad-b7a1-a45bcdbc49b8&pf_rd_p=e8c4e9fa-b01e-4fcd-baf4-e39b1f74d04d&pf_rd_r=V9FM312QK4R5BZ1GMBEE&pd_rd_wg=6VyQf&pd_rd_r=a8b9df57-f77d-4994-88d4-a724bc4c2e68&pd_rd_i=B0DVCFHYPP) | $4.04 |
| rtc module | 1 | time tracking | [Link](https://robu.in/product/ds3231-rtc-module-precise-real-time-clock-i2c-at24c32/) | $1.32 |
| S8050 transistor | 5 | works as a switch to buzzer | [Link](https://robu.in/product/s8050j3y-alj-25v-300mw-800ma-npn-sot-23-bipolar-bjt-rohs/) |$1 |
| 1k resistor | 5 | to work without the connection  | [Link](https://robu.in/product/1k-resistor-smdr-0402-pack-of-50/) | $1  |
| jumper wires | 1 | to solder with rtc  | [Link](https://robu.in/product/male-to-female-jumper-wires-40pcs-20cm/) | $0.53 |
| 1N4148 diode | 1 | to solder with rtc  | [Link](https://robu.in/product/1n4148-multicomp-pro-1n4148-diode-ultrafast-recovery-150ma-75v-do-204ah-2-2/) | $0.16 |
| m3screws | 8 | to fix the case | [Link](https://robu.in/product/easymech-m3-x-16mm-hex-allen-csk-ss-304-screw-dia-3mm-length-16mm/) | $1.07 |
| pcb case | 1 | printing  | [Link](https://printlegion.hackclub.com/) | $8.21  |
| total charges | - |      -        |                          -                               | $43.97 | 

tier 2 project 
updated bom

## Made with

KiCad, Onshape, , Arduino IDE, 

## Build 

build in progress , will be updated before jan 30

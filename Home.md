# Welcome to the stairsJs wiki!
StairsJs is a minimal NodeJS app to automatically drive the stairs LED lights using 2 passive infra red detectors (PIRs) and uses the current sunset and sunrise times to activate the stair LED lights when someone enters the PIR detection zone.
It uses a few packages for logging (bunyan) and of driving the input and outputs: GPIO (onoff).
It can run by it own (after installation no internet required).
Currently working on a client app (react application) to show the status and give control to the stairs program ; but this is optional and not required.

## Purpose 
The goal of this project is to build a nice led-light for my stairs (which I renovated recently) and to learn the raspberry PI, nodeJS and GPIO programming

## Hardware
List of each component and link to specification


| Picture 	| Quantity 	| Component | Remark / Chosen Mode 	|
|---	|---	|---	|---	|
| ![PIR detector](https://github.com/Vinz68/stairsJs/blob/master/doc/components/Components_files/Image01.png)   | 2 	| Passive Infra Red (PIR) Detector 	| SR501 HC-SR501 [IR Pyroelectric Infrared PIR module Motion Sensor Detector](https://www.aliexpress.com/item/Free-Shipping-1PCS-SR501-HC-SR501-Adjust-IR-Pyroelectric-Infrared-PIR-module-Motion-Sensor-Detector-Module/1874938103.html?spm=a2g0s.9042311.0.0.q8TePV)	|
| ![Relais](https://github.com/Vinz68/stairsJs/blob/master/doc/components/Components_files/Image02.png) 	| #stairs 	|  Relays (to switch on the Led Strips with 12 VDC)	| Depending the number of stairs, buy enough relais, or combine with one or more 8 channel relays. [8 Channel DC 5V Relay](https://www.aliexpress.com/item/8-Channel-DC-5V-Relay-Module-Raspberry-Pi-DSP-AVR-PIC-ARM/32649865551.html?spm=a2g0s.9042311.0.0.WtYdc5)	|
| ![LED Strip](https://github.com/Vinz68/stairsJs/blob/master/doc/components/Components_files/Image03.png) 	| #stairs 	| Flexible Led Strips 	| Buy two or more  5m led strip and cut for each stair the needed stair length. [SMD 2835 Flexible LED Strip 120led/m 600Leds](https://www.aliexpress.com/item/SMD-2835-Flexible-LED-Strip-120led-m-600Leds-White-Warm-White-Blue-Green-Red-12V-Non/32643897326.html?spm=a2g0s.9042311.0.0.WtYdc5) 	|
| ![5V Power](https://github.com/Vinz68/stairsJs/blob/master/doc/components/Components_files/Image04.png) 	| 1 	| 5 Volt Power supply 	|  Stable 5V for the Controller [DC step-down Converter Module 24 / 12V to 5V / 5A power supply](https://www.aliexpress.com/item/DC-step-down-Converter-Module-24-12V-to-5V-5A-power-supply/32813327621.html?spm=a2g0s.9042311.0.0.A7yCHa)	|
| ![12V Power](https://github.com/Vinz68/stairsJs/blob/master/doc/components/Components_files/Image05.png) 	| 1 	|  12 Volts Power supply for the Led Strips	| Stable 12 Volts for the Led Strips . [Switching power supply 100W 12v 8A,Single Output ac-dc voltage converter for Led Strip,AC110V/220V Transformer to DC 12V](https://www.aliexpress.com/item/switching-power-supply-100W-12v-8A-Single-Output-ac-dc-voltage-converter-for-Led-Strip-AC110V/32792597680.html?spm=a2g0s.9042311.0.0.27424c4dCaFt6O) 	|
| ![Computer board](https://github.com/Vinz68/stairsJs/blob/master/doc/components/Components_files/Image06.png) 	| 1 	| Controller, single board mini computer. 	| [Raspberry Pi 3 Model B or B+](https://thepihut.com/products/raspberry-pi-3-model-b-plus) Board 1GB LPDDR2 BCM2837 Quad-Core Ras PI3 B,PI 3B,PI 3 B with WiFi&Bluetooth 	|
| ![LED Dimmer](https://github.com/Vinz68/stairsJs/blob/master/doc/components/Components_files/Image07.png) 	| 1	|  	|  Dimmer for the Led Strips [LED Dimmer dedicated DC 12V 24V 8A](https://www.aliexpress.com/item/LED-Dimmer-dedicated-DC-12V-24V-8A-Single-Color-LED-Controller-96W-Adjustable-Brightness-Controller-For/32820530379.html?spm=2114.search0604.3.15.5f8d66c4MCHCQg&s=p&ws_ab_test=searchweb0_0,searchweb201602_5_10152_10151_10065_10344_10068_10342_10343_10340_10341_10696_10084_10083_10618_10304_10307_10820_10821_10301_10843_10059_100031_524_10103_10624_10623_10622_10621_10620,searchweb201603_32,ppcSwitch_5&algo_expid=f82ed722-e0a9-4225-9ca7-f78e000e964e-5&algo_pvid=f82ed722-e0a9-4225-9ca7-f78e000e964e&priceBeautifyAB=0)	|

## Electric Scheme

![Schema](https://github.com/Vinz68/stairsJs/blob/master/doc/scheme/schema.png) 

I should use a tool to make it better looking...someday...

## Program pin usage

![Schema](https://github.com/Vinz68/stairsJs/blob/master/doc/scheme/pin-usage.jpg) 



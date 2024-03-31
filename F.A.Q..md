**Q. Does the 1 Watt LoRa module really make a difference? Do I need such a powerful radio module?**

A.  We believe it does. One of our users tested LightTracker Plus on a ship (tanker), and we saw amazing results (600 km) like the following one:

![image](https://github.com/lightaprs/LightTracker-Plus-1.0/assets/48382675/3343ed6a-3889-4749-b46c-92f86f8bfe87)
![image](https://github.com/lightaprs/LightTracker-Plus-1.0/assets/48382675/f862731d-ec07-49a2-a2a7-005dc43e645d)
![image](https://github.com/lightaprs/LightTracker-Plus-1.0/assets/48382675/48721be2-2d4b-488c-a22f-84eee2b3ad4f)
![image](https://github.com/lightaprs/LightTracker-Plus-1.0/assets/48382675/02cc97b9-1df7-4cfa-96d3-fdf9985bf3bc)

**Q. If I purchase LightTracker Plus, should I also purchase an antenna?**

A. LightTracker Plus is shipped with a 433 MHz rubber duck antenna, allowing you to begin using the module immediately. However, please note that this antenna is low-cost and low-gain (2 dBi). Manage your expectations accordingly.

**Q. Does LightTracker Plus support 0.96 inch OLED screens?**

A. Yes, it does. However, you will need to purchase an OLED screen separately, ensuring it has the correct pinout order (VCC, GND, SCL, SDA). 

![lightracker_plus_oled_screen](https://github.com/lightaprs/LightTracker-Plus-1.0/assets/48382675/8bd49cb4-cf1d-4eb9-9528-968d8f1d4236)

**Q. What about batteries and the case?**

A. LightTracker Plus includes an onboard 18650 Battery Holder. However, you will need to purchase an 18650 battery and a Type-C power cable separately. Additionally, if you require a case, you will need to 3D print the model (STL) files. These files can be found in the repository under the "stl-files" folder.

![lightracker_plus_with_case_screen](https://github.com/lightaprs/LightTracker-Plus-1.0/assets/48382675/f5b10588-dd59-409d-bf75-46602d46c96a)

**Q. Do I need a charger for the 18650 battery too?**

A. No, you don't. LightTracker Plus comes with a built-in charging circuit. This circuit charges the battery directly in the holder. All you need is a Type-C power cable and 5V power adapter.

**Q. Can you share dimensioning for the mounting holes?**

Front:
![lighttracker_plus_dimensions_front](https://github.com/lightaprs/LightTracker-Plus-1.0/assets/48382675/c328791b-a77e-47c7-8ddf-be6ce71b0609)

Back:
![lighttracker_plus_dimensions_back](https://github.com/lightaprs/LightTracker-Plus-1.0/assets/48382675/62fdcba2-6b4e-40eb-bcc1-cfdc08ac9151)

**Q. I need LightTracker Plus for LoRa APRS, should I install any firmware?**

A. No, you shouldn't. The LightTracker Plus is shipped preloaded with LoRaAPRS software. All you need to do is configure it using the web interface. Check out [LightLoRaAPRS](https://github.com/lightaprs/LightLoRaAPRS) repo for more information.

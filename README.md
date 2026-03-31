# OpenShock-Do-It-Yourself
OpenShock Do It Yourself

Why pay for PiShock when you can Do It Yourself for a fraction of the price. 

# Buy List

* [CaiXianlin Shocker](https://wiki.openshock.org/hardware/shockers/caixianlin)

* 1x [433MHz RF Wireless Transceiver Kit](https://www.aliexpress.us/item/2251832634295432.html)

<img width="237" height="167" alt="image" src="https://github.com/user-attachments/assets/71aea000-6db0-4e1d-8a48-3683ed9d2ece" />

* Wiring (If you can't solder then get some [Breadboard Jumpers Male to Female](https://www.aliexpress.us/item/3256803032782196.html) and use a hot glue gun)
* Solder and soldering iron or hot glue gun if you are using jumpers
* 1x [Waveshare ESP32-S3 Zero (Mini Development Board)](https://www.amazon.com/Waveshare-Development-ESP32-S3FH4R2-Multi-Function-3PCS/dp/B0CR2RH7PS)

  <img width="393" height="372" alt="image" src="https://github.com/user-attachments/assets/e499b200-b904-406f-a79f-09b2f9620631" />


# Flashing Waveshare

1. Install [Drivers](https://download.openshock.org/drivers/CP210x_Universal_Windows_Driver.zip)
2. Hold down the B Button and plug in the USB C
   
<img width="120" height="56" alt="image" src="https://github.com/user-attachments/assets/a7c44131-a877-434c-9f25-adbeb4ab3535" />

3. Go to https://next.openshock.app/flashtool and Select Device. Should come up as port # something. Just click on it.

   <img width="303" height="64" alt="image" src="https://github.com/user-attachments/assets/57ce563c-06be-46e2-a5cc-b131e447278b" />

5. Select Stable Channel, Waveshare_esp32_s3_zero, check erase before flashing and click Flash

   <img width="1166" height="308" alt="image" src="https://github.com/user-attachments/assets/71bf2e18-6e4d-4288-a9e3-d21bb8bc2767" />

6. Give it a few mins to finish

# Wiring

Green - Wire to Pin 1
Red - Wire to 3v power
Black - Wire to GND

<img width="380" height="373" alt="wiring" src="https://github.com/user-attachments/assets/d6494cab-3eeb-4838-bdf3-a23236b9931a" />

# Setup 

1. Plug in the USB C Power
2. Find the SSID on your phone's wifi
3. GPIO Pin is set to 1
4. Connect to your wifi and link to your open shock account

Follow first time setup https://wiki.openshock.org/guides/openshock/first-setup




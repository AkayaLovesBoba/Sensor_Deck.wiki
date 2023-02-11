There are a few steps you will need to take in order to use the temp/humid sensors.

Download this code:

https://github.com/Seeed-Studio/Grove_Temperature_And_Humidity_Sensor

Click on code in the top right corner, the button should be green.

![Code access for humi temp](https://user-images.githubusercontent.com/86013420/218243048-9a1513da-8db7-4d08-973f-35501c654235.png)

Click on Download ZIP

![Downloading the zip for humi temp](https://user-images.githubusercontent.com/86013420/218243049-0ad150a7-07eb-4c5e-9c08-201179140302.png)

In the Arduino IDE click on Sketch in the top menu

![Clicking on sketch for temp humi](https://user-images.githubusercontent.com/86013420/218243153-b1cfba2c-ad7c-4aef-9c39-dbe593fcc1c2.png)

Click on Include Library

![Click on include library for temp humi](https://user-images.githubusercontent.com/86013420/218243192-c5d75c8f-ae4d-4336-8b79-1ae1505e9fc3.png)

Click on add .ZIP Library

![add zip for temp humi](https://user-images.githubusercontent.com/86013420/218243273-b2a64aaa-bc85-4b85-b4d9-b80c10804ab8.png)

Select the grove temperature and humidity sensor zip file. Please note that unless you changed your settings or moved the file (like I did) this will be in your **Downloads** folder

![Zip download for temp humi](https://user-images.githubusercontent.com/86013420/218243380-a4f5e246-8e08-4c38-b515-822f44a7815a.png)

Go back to the Include Library tab from Sketch at the top of the file

![Include library 2 for temp humi](https://user-images.githubusercontent.com/86013420/218243795-888315c8-7594-4c67-ada6-1cafd4eb2df6.png)

Click on Grove Temperature and humidity sensor under Contributed libraries

![Grove temp and humi under contributed ](https://user-images.githubusercontent.com/86013420/218243597-11810ff7-2d20-4dc7-91e0-93275ba18bcc.png)

Click on this link (dw about the errors, I checked the code and it will not do anything malicious to your computer):

http://hobbyist.co.nz/sites/default/files/WeatherStation/DHT.zip

Go back to the Include Library tab from Sketch at the top of the file

![Include library 2 for temp humi](https://user-images.githubusercontent.com/86013420/218243795-888315c8-7594-4c67-ada6-1cafd4eb2df6.png)

Click on add .ZIP Library

![add zip for temp humi](https://user-images.githubusercontent.com/86013420/218243273-b2a64aaa-bc85-4b85-b4d9-b80c10804ab8.png)

Select the DHT zip file. Please note that unless you changed your settings or moved the file (like I did) this will be in your **Downloads** folder

![DHT zip for temp humi](https://user-images.githubusercontent.com/86013420/218244225-6ad14d14-9746-44e3-a559-e9aedd6be9a0.png)

Set up the Sensor like this:

![DHT11-interfacing-with-arduino](https://user-images.githubusercontent.com/86013420/218244336-71129d00-390d-4637-a8d4-6671a5359cd8.jpg)

You will need 3 male to male wires

The **black** wire on the sensor will need to attach to the **GND** port on the Arduino (5 or 6 ports down on the left side of the Arduino)

The **red** wire on the sensor will need to attach to the **5V** port on the Arduino (2 or 5 ports down on the left side of the Arduino)

The **yellow** wire on the sensor will need to attach to the **2** port on the Arduino (3 ports UP on the RIGHT side of the Arduino)

The **white** wire on the sensor SHOULD NOT BE ATTATCHED TO ANYTHING AT ALL

one you are done with those steps insert my code at

https://github.com/AkayaLovesBoba/Sensor_Deck/blob/main/Temperature%20and%20Humidity%20Sensor.ino

Click the Verify button in the top left corner

![Hit verify for temp humi](https://user-images.githubusercontent.com/86013420/218244637-40f2498e-4862-481f-929e-76bf4691e595.png)

Click the Upload button right next to it

![Hit the upload button](https://user-images.githubusercontent.com/86013420/218244685-12b69108-54b6-4fdc-989b-b84a304f40cb.png)

Click on Tools

![Hit tools humi temp](https://user-images.githubusercontent.com/86013420/218244729-f09241e5-68fc-4cb0-a5d7-bc2ea371d89b.png)

Click on Serial Monitor

![Hit serial monitor humi temp](https://user-images.githubusercontent.com/86013420/218244774-4d8cb8bc-ccfb-47d9-bc74-9ca5ecb1c187.png)

You should see something like this:

![temp humi serial monitor](https://user-images.githubusercontent.com/86013420/218244858-4556c3b4-a0a1-444c-9c46-a5e6059c82ef.png)

If you see this, you should be ready to go!

Good luck out there!!!
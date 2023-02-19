## setting up to control the mx50 from korg nanokontrol2:
 
we need to edit two lines in the default code to set it for mx50:

[this](https://github.com/cyberboy666/_transcribe_/blob/main/software/src/main.cpp#L191) line:
```
Serial1.begin(9600, SERIAL_8N1); // use SERIAL_7O1 for mx50, ,default (SERIAL_8N1) for kramer, ave55 and extron // 
```

needs to be changed to:
```
Serial1.begin(9600, SERIAL_7O1); // use SERIAL_7O1 for mx50, ,default (SERIAL_8N1) for kramer, ave55 and extron // 
```

and [this](https://github.com/cyberboy666/_transcribe_/blob/main/software/src/main.cpp#L221) line:
```
if(midiChannel == 0){setAVE55nanokontrolMap();}
```

needs to be changed to:
```
if(midiChannel == 0){setMX50nanokontrolMap();}
```

next check the jumpers are set like this:

![image](https://user-images.githubusercontent.com/12017938/219906762-da7a05e1-10f2-4384-850e-028a6bd6f075.png)

1. nanokontroler is connect to transcribe, pro-micro is connected to my laptop and the dsub9 is connected to mx50
 
![image](https://user-images.githubusercontent.com/12017938/219906776-0b864b1a-b5ef-4d2f-82f7-c48ae69f7e9d.png)

![image](https://user-images.githubusercontent.com/12017938/219906786-4978f462-b80d-4d9d-8ec6-6b20c2d9ddd0.png)

![image](https://user-images.githubusercontent.com/12017938/219906795-32fd1cb5-6ecd-4f77-a679-46f74d35a905.png)

2. after powering up the transcribe top left led is on on pro-micro to indicate power
 
3. after transcribe is receiving power i press the usb-host-connect button to connect it to the nanokontrol - this results in nanokontrol topleft white led coming on.
 
4. by opening up visual studio code and then opening the 'software' folder within the transcribe source folder we should be able to access the serial monitor (little plug in the bottom of vscode screen)
 
5. now pressing a button on the nanokontroller results in led on bottom right of  pro-micro switching on and off - moving the slider results in light coming on for duration of the movement - this indicates that the nanokontrol is connected and the code processing these inputs is running
 
6. also when button is pressed on nanokontroller we should now see a printout in serial monitor:
 
```
32<-note (midiParam1)
0<-channel (midiChannel)
176<-command (midiCommand)
127<-value (midiParam2)

VCC:AOF<-cmd
```
 
7. on the mixer i have one channel set to "MATTE" which outputs white, other channel is set to source_1 which is outputting black - monitoring the display receiving output from the mixer i can see that moving the t-bar wipes image between black and white
 
8. now moving the first fader on the nanokontroller and monitoring the display i can also see this wipe between black and white - confirming that for me the transcribe circuit is working (note that i am seeing a bit laggy / jumping around between these wipes on my mx50 - this i believe unfortunately is an issue/bug with the firmware on my mx50 code - im not sure at this stage what can be done on our end to improve this )
 
video of my setup: https://videos.scanlines.xyz/w/vSNDHiPopQZR9Jsxj49xfW
 
code i used is exactly as on github but with those two lines changes
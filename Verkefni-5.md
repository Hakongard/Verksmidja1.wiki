* 5.1 Pushbutton (Digital Input) [video](https://www.youtube.com/watch?v=VLX9IW6F-lc&feature=youtu.be&fbclid=IwAR0ZfFyNPhPVDCT9l-N4W0zDATgL5YuMKv44ry5M_PkSDCdwm5PLSdFQZc8)
[Kóðinn](https://github.com/Hakongard/Verksmidja1/blob/master/VERK/Button/Button.ino)
1. Ef það myndi tengja 5V í staðinn fyrir jörð. Myndi það verða öfugt þá myndi ljósið vera kveikt þangað til það væri ýtt á hnappinn.
2. Ef pinni 2 væri ekki tengdur við jörð væri hann ekki að fá að hann er 0 svo hann myndi senda skilaboð að hann væri HIGH og ljósið myndi kvikna.
3. Ég breytti úr þessu: ![](https://github.com/Hakongard/Verksmidja1/blob/master/Screenshots/Screenshot%20(5)_LI.jpg)

   Í þetta: ![](https://github.com/Hakongard/Verksmidja1/blob/master/Screenshots/Screenshot%20(6)_LI.jpg)

* 5.2 Potentiometer (Analog Input)[video](https://www.youtube.com/watch?v=DzM7DuQPAdQ&feature=youtu.be&fbclid=IwAR1B8gKNa_JCoEm9tlC46i3JAko-MV_jOFaQLl4T1wv9kREly8TQVTS4JO4)
[Kóði](https://github.com/Hakongard/Verksmidja1/blob/master/VERK/AnalogInput/AnalogInput.ino)
1. ADC breytir 0V-5V (analog) í tölur frá 0-1023 (digital)
2.  Þá þarf analog pinninn ekki að þýða. 

* 5.3 Using the Serial Monitor [video](https://www.youtube.com/watch?v=HjbXj9E52-I&feature=youtu.be&fbclid=IwAR2Lcrxxy9uyl5v_Xhnd1rr8e2UbZqiEvOr5rAkfJGav4TkO0_sECCMAtXM)

1. Það þýðir hversu hratt hann á að hafa samskipti, hversu marga bita á sek. Til dæmis 9600 baud er 9600 bitar á sek. Ef þú Hækkar töluna fer samskipti hraðar en það gæti farið of hratt til að höndla það.

* 5.4 Photoresistor (Analog Input)[video](https://www.youtube.com/watch?v=I8upiYbXpnA&feature=youtu.be&fbclid=IwAR0uM9Yl65DW04wv7BWPCo8SegtAa1A5Zgm3PKLvdPAvB6emj5pMyKyPIVQ)

1. ???????

* 5.5 Ultrasonic Distance Sensor [video ](https://www.youtube.com/watch?v=_EEp5PXU2ko&feature=youtu.be&fbclid=IwAR28PTwAq49S4MeVRc6v7e2c808OL4OMWh5_L2ikTf4eWjgaDV4Y9TuK9lM)
[Kóði](https://github.com/Hakongard/Verksmidja1/blob/master/VERK/ultra_sonic/ultra_sonic.ino)
1. Les echo pinan og skilar ferðatíma hlóðbylgjana í micró sek.

* 5.6 Project 5: Mood Cue (servo motor) [Kóði](https://github.com/Hakongard/Verksmidja1/blob/master/VERK/servo_motor/servo_motor.ino)
1. Það þarf rafþéttir því þegar servo mótorinn byrjar að hreyfast dregur hann meiri straum heldur þegar hann er að snúast sem breytir spennu stiginu á brauðbrettinu en rafþétturnar gera þetta jafna það út. En ef þú snýrð þeim öfugt geta þær sprungið.
2. Servo mótor er sérstakur því hann fer ekki í heilan hring heldur fer í átkveða stöðu og verður þar.

* 5.7 Project 6: Light Theremin (hátalari og ljósviðnám) [Kóði](https://github.com/Hakongard/Verksmidja1/blob/master/VERK/LightTheremin/LightTheremin.ino)
1. Verkahlutfall stjórnar hraða tíðnar til dæmis ef þú lækkar prósentuna þá verður tíðnin lægri.
2. Tíðni er mæld í Hertz til dæmi ef 440 Hz tónn fer 440 tímabil á hverri sek.

 

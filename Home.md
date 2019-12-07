
_5.1 Pushbutton (Digital Input) (2%)_
* Hverju myndi það breyta ef við myndum tengja viðnám fyrir hnappinn í 5V í staðinn fyrir jörð (GND)?
#### **Þá er stöðugt ljós í peru**
* Afhverju þarf pinni 2 að vera tengdur við jörð?
#### **Það er svo straumurinn getur fært sig**
* Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.
[Video af pushbutton]{https://github.com/flamingflarion/Verk-Verkefni5/blob/master/pushbutton_digital_input_1/pushbutton_digital_input_1.ino}
[Kóði]{}

_5.2 Potentiometer (Analog Input)(2%)_
* Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?
* Hvað gerist ef við tengjum digital skynjara við analog pinna?
_5.3 Using the Serial Monitor (2%)_
* Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?

_5.4 Photoresistor (Analog Input) (2%)_
* Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
* analogWrite(9, map(sensorValue, 0, 1023, 0, 255));

* 5.5 Ultrasonic Distance Sensor (2%)
* Breyttu kóðanum þannig að hann vinnur eingöngu með sentimetra.
* Hvað gerir timeout í eftirfarandi falli? pulseIn(pin, value, timeout);

_5.6 Project 5: Mood Cue (servo motor) (2.5%)_
* Hvers vegna þarf að nota rafþéttir (e. capacitor) og hvað ber að varast við notkun þeirra?
* Afhverju snýst servo motor venjulega aðeins í hálfhring (180 gráður) en ekki í heilan hring (360 gráður)?

5.7 Project 6: Light Theremin (hátalari og ljósviðnám) (2.5%)
* Hvað er verkhlutfall (e. duty cycle) og hvernig tengist það tíðni (e. frequency)?
* Tíðni (e. frequnzy) er mæld í Hertz (Hz). Útskýrðu hvernig það er gert.
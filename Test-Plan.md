![TITLE](https://github.com/tjgilbert/ece411/blob/master/HW6TitlePage.JPG)

![](https://github.com/tjgilbert/ece411/blob/master/ToCHW6.jpg)



**1.0 - Introduction** <br />
 This document provides a test plan to check compliance with the PDS document. The relevant design documentation is enumerated in section 2. A brief overview of the project is given in section 3.1 and a glossary of terms in 3.2 . <br \>


Required equipment to perform the tests is listed in section 4. The tests themselves are listed in the remaining sections. Unit tests for the various modules are in section 5. The unit tests are written such that the doctrine of concurrent engineering can be implemented. All tests are given more specific test case detailing as per Homework 6 requirements.  <br \>




**2.0 Design Documentation**  
* _2.1_ [Product Design Specifications](https://github.com/tjgilbert/ece411/blob/master/Docs/Assignment%20Docs/ece411_PDS.pdf)   
* _2.2_ [USB Power Spec - _From a Texas Instruments Application Note on USB Power_](http://www.ti.com/lit/an/slyt118/slyt118.pdf)
* _2.3_ [Coil Driving MOSFET Datasheet](https://github.com/tjgilbert/ece411/blob/master/Docs/Datasheets/RFD16N05LSM.pdf)








**3.0 - Overview** <br />
_3.1 - Operational Description_   
This project was designed for the ECE 411 Introduction to Industry Design at Portland State University for Fall 2016. The project serves as a proof of concept for a wireless inductive charger of a USB device. The project will be tested with smart phones, 2 iPhones and 2 Samsung smart phones, those belonging to the group members. The main goal of the project is to transmit enough power from the primary coil to the secondary coil to rectify to USB 2.0 spec power. Qualification of USB 2.0 spec power will be verified by the USB device beginning to charge.


_3.2 - Definition of Terminology_  
the USB device is assumed to be a smart phone. 
USB specifications are 4.4V-5.1V at one unit load defined at 100 mA for USB 2.0, and 150 mA for USB 3.0. A USB device may draw a maximum of 5 units of load (500 mA) for USB 2.0, and 6 units (900 mA) for USB 3.0. at The USB 1.x and 2.0 specifications provide a 5 V supply on a single wire to power connected USB devices. 
A unit load is defined as 100 mA in USB 2.0, and 150 mA in USB 3.0. A device may draw a maximum of 5 unit loads (500 mA) from a port in USB 2.0; 6 (900 mA) in USB 3.0. 5 volt half an amp. Mean specifications are 5 Volts at 5 Amps.


_3.3 - Computational Methods_    
For test 5.2.2 as this is a current test but we measure voltage we can simply divide the measured voltage by the load resistor: I = V/R .       




**4.0 - Test Preparation and Required Equipment** <br />
_4.1 - Test Forms (to be found below Section 9)_ <br />
_4.2 - Required Equipment_   
* _4.2.1 Oscilloscope - with the following specs:_   
 * At least 500 KHz Bandwidth   
 * At least +/- 10V voltage range  
 * Recommended min 100 mV/Div  


_4.2.2 Voltmeter Recommended Feature_
 * Bench-top with at least +/- 10V range   


_4.2.3 Signal Generator_
* Must generate square wave signals at 246 KHz*


_4.2.4 Non-Contact Thermometer_
* Handheld Infrared Type* 


_4.2.5 Dummy Load_   
* Resistor, ceramic power type. 10Ω, 10W 


_4.4.1 - Test Preperation_     
* Firmware to be loaded onto MCU.


**5.0 Unit Tests (Subsystems)**<br />
*Power Supply Module*    
* _5.1.1 Power Supply Voltage Test_ - Check that voltage of the "Wall Wart" power supply is 12 V     
* _5.1.2 5V Power Supply Test_ - Check that the voltage regulator is outputting 5V to the MCU    


*Receiver Module*     
* _5.2.1 Voltage Output Test_ - Check voltage after rectifier for USB 2.0 spec value _4.75 - 5.25 V_ as per Req. 2.1 in PDS
* _5.2.2 Current Output Test_ - Check voltage after rectifier with 10Ω resistive load and divide by 10 to get current.With 5v current should read 500 mA as per Req. 2.1 in PDS      


*Transmitter Module*      
- _5.3.1 Frequency Check_ -With Oscilloscope check PWM frequency is _246 KHz_     
- _5.3.2 Temperature of Coil Driving Transistor_ - Not to exceed Tj value in document 2.3(datasheet)  _150 Deg. C_    
- _5.3.3 Temperature of enclosure surface - Not to exceed _35 Deg. C_ as per Req. 2.5.2 in PDS
- _5.3.4 Reed Switch - Verify MCU reads state of the reed switch_

**6.0 Integration Test**<br />
_6.1 Receiver module pursuant with tests 5.2.1 and 5.2.2 while excited by transmitter module_
   
**7.0 Acceptance Tests**<br />
_7.1 Compatible with iPhone_ Apple specific 2.1 V  USB data-pin bias._ 

**8.0 Parametric Tests**<br />
_8.1 Power transfer test_ Test that the receiver will output USB 2.0 spec power as driven from the transmitter coil into a 10Ω resistive load._  


**9.0 Functional Tests**     
_9.1 DC output Bias test_ Test output voltage levels of complete device for USB 2.0 compliance._     
_9.2 Basic functionality Test_ Test that phones will indicate they are charging when set up with device. As per Req. 1.1 in PDS     
_9.3 Idle Test_ Device current draw diminishes when connected unit is full_      
_9.4 Sleep Test_ Test that indicator lights illuminate when device current draw diminishes. As per Req. 14.4 in PDS    
_9.5 Charging Indicating test_ Test that the indicator lights illuminate when a device is placed on the charging pad. As per Req. 14.3 in PDS    

**Appendix**<br />

**Test Case 5.2.1**<br />

![](https://github.com/tjgilbert/ece411/blob/master/TestCaseDCoutR2.PNG)<br \>

**Test Case 5.2.2**<br />

![](https://github.com/tjgilbert/ece411/blob/master/TestCase522CurrentOut.PNG)<br \>


**Test Case 5.3.1** <br \>


![](https://github.com/tjgilbert/ece411/blob/master/TestCaseMCUpwm.png)<br \>


**Test Case 5.3.2**<br \>


![](https://github.com/tjgilbert/ece411/blob/master/TestCaseTemperatureTransistors.png)<br \>
**Test Case 5.3.3**<br \>


![](https://github.com/tjgilbert/ece411/blob/master/TestCaseTemperatureEnclosure.png)<br \>

**Test Case 5.3.4** <br \>
![](https://github.com/tjgilbert/ece411/blob/master/TestCaseMCUswitch.png)







[https://docs.google.com/a/pdx.edu/document/d/1hl84QZnclVYwEGow1xrVOVQ7X8g18DWTUDAPwVHtf9I/edit?usp=sharing](https://docs.google.com/a/pdx.edu/document/d/1hl84QZnclVYwEGow1xrVOVQ7X8g18DWTUDAPwVHtf9I/edit?usp=sharing)


## HW No. 6 - Test Plan## 

**1.0 - Introduction** <br />
_1.0 This document provides a test plan to check compliance with the PDS document. The relevent design documentation is enumerated in section 2. A brief overview of the project is given in section 3.1 and a glossary of terms in 3.2 . <br \>

Required equipment to perform the tests is listed in section 4. The tests themselves are listed in the remaining sections. Unit tests for the various modules are in section 5. The unit tests are written such that the doctrine of concurrent engineering can be implemented. Two of these tests are detailed in greater detail as per Homework 6 requirements.  <br \>


**3.0 - Overview** <br />
_3.1 - Operational Description_   
This project was designed for the ECE 411 Introduction to Industry Design at Portland State University for Fall 2016. The project serves as a proof of concept for a wireless inductive charger of a USB device. The project will be tested with smart phones, 2 iPhones and 2 Samsung smart phones, those belonging to the group members. The main goal of the project is to transmit enough power from the primary coil to the secondary coil to rectify to USB spec power. Qualification of USB spec power will be verified by the USB device beginning to charge.
_3.2 - Definition of Terminology_  
In the test set up and predicted use of the setup the USB device is assumed to be a smart phone. USB specifications are 4.4V-5.1V at one unit load defined at 100 mA for USB 2.0, and 150 mA for USB 3.0. A USB device may draw a maximum of 5 units of load (500 mA) for USB 2.0, and 6 units (900 mA) for USB 3.0. at The USB 1.x and 2.0 specifications provide a 5 V supply on a single wire to power connected USB devices. A unit load is defined as 100 mA in USB 2.0, and 150 mA in USB 3.0. A device may draw a maximum of 5 unit loads (500 mA) from a port in USB 2.0; 6 (900 mA) in USB 3.0. 5 volt half an amp. Mean specifications are 5 Volts at 5 Amps.
_3.3 - Computational Methods_    


**4.0 - Test Preparation and Required Equipment** <br />
_4.1 - Test Forms_ <br />
_4.2 - Required Equipment_   
_4.2.1 Oscilloscope - with the following specs:_   
* At least 500 KHz Bandwidth   
* At least +/- 10V voltage range  
* Recommended min 100 mV/Div  



_4.2.2 Voltmeter Recommended Feature_
* Benchtop with at least +/- 10V range   

_4.2.3 Signal Generator_
*Must generate square wave signals at 246 KHz*

_4.3.4 Non-Contact Thermometer_
*Handheld Infrared Type* 


_4.4.1 - Test Preperation_     
*Firmware to be loaded onto MCU.

**5.0 Unit Tests (Subsystems)**<br />
*Power Supply Module*    
_5.1.1 Power Supply Voltage Test_ - Check that voltage of the "Wall Wart" power supply is 12 V     
_5.1.2 5V Power Supply Test_ - Check that the voltage regulator is outputting 5V to the microcontroller    

*Receiver Module*     
_5.2.1 Voltage Output Test_ - Check voltage after rectifier for USB spec value _4.5 - 5 V_
_5.2.2 Current Output Test_ - Check voltage after rectifier with 10 Ohm resistive load and divide by 10 to get current.       

*Transmitter Module*      
_5.3.1 Frequency Check_ -With Oscilloscope check PWM frequency is _246 KHz_     
_5.3.2 Temperature of Coil Driving Transistor_ - Not to exceed Tmax value in data sheet _150 Deg. C_    
_5.3.3 Temperature of enclosure surface - Not to exceed _35 Deg. C_ as per Req. 2.5.2 in PDS
_5.3.4 Reed Switch - Verify MCU reads state of the reed switch_

  
**6.0 Integration Test**<br />
_6.1 Receiver module persuant with tests 5.2.1 and 5.2.2 while excited by transmitter module_

_6.0.1 Power transfer test_ Test that the receiver will output USB spec power as driven from the transmitter coil into a 10O resistive load._      


**7.0 Acceptance Tests**<br />

7.0.1 Test


**Test Case 5.2.1**<br />

![](https://github.com/tjgilbert/ece411/blob/master/TestCaseRxOutput.JPG)


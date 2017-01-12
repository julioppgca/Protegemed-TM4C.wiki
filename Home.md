Version 1.04  July 2014  Labs are based on CCS 6.0 and TivaWare 2.1.0.12573

== Preface ==

The intent of this workshop is to be a place where a person with a few C skills and some microcontroller experience can familiarize themself with the Tiva TM4C129x series parts, Code Composer Studio, TivaWare for C Series and the process of programming these microcontrollers. If you lack C programming skills, there are many courses on the Internet where you can gain them ... that knowledge can form the basis for a rewarding career.

If you are migrating from earlier Stellaris devices, please refer to [http://www.ti.com/general/docs/lit/getliterature.tsp?literatureNumber=spma050a&fileType=pdf this] document for more information.

== Overview ==

The '''Creating IoT Solutions with the Tiva C Series Connected LaunchPad Workshop''' is an in-depth, hands-on introduction into the basics of creating IoT solutions using the EK-TM4C1294XL Connected LaunchPad including:

[[Image:CLP-Side-2-low_res.jpg|right|350px|Connected LaunchPad Board]]

# '''Intro to TM4C Devices, LaunchPad and Cloud Services'''
# '''Intro to Code Composer Studio'''
# '''TivaWare, Initialization and GPIO'''
# '''Ethernet Port'''
# '''Interrupts and the Timers'''
# '''ADC and the Educational Boosterpack'''
# '''PWM and QEI'''
# '''I2C, SensorLib and GUI Composer'''
# '''SPI and the QSSI'''
# '''UART'''
# '''USB'''
# '''Memory, Security and the MPU'''
# '''Floating Point Unit'''
# '''DMA'''
# '''Low Power Modes'''
# '''Graphics Library'''

Each chapter includes an in-depth lab that will step you through the usage, programming and testing of the peripheral(s) or tool(s) covered.

== Details  ==

The workshop is based on the low cost, expandable EK-TM4C1294XL Connected LaunchPad Evaluation Kit[http://www.ti.com/tool/ek-tm4c1294xl]. The LaunchPad board features a 120MHz TM4C1294NCPDT microcontroller, on-board emulation and 2 sets of 40-pin BoosterPack XL format expansion pins. The TM4C1294NCPDT microcontroller has 1MB of flash memory, 256kB of RAM, 6KB of EEPROM, two 12-bit 2MSPS analog to digital converters, a USB 2.0 OTG/H/D port, an Ethernet port, a hibernation module, motion control, other serial connectivity and flexible GPIO.

TI's Tiva C Series (TM4C129x) devices[http://www.ti.com/lsds/ti/microcontroller/tiva_arm_cortex/c_series/tm4c_arm_cortex-m4/overview.page?DCMP=tivac-series&HQS=tiva] are supported by several Integrated Development Environments:

*IAR Systems Embedded Workbench[http://www.iar.com/],
*ARM®’s Keil™ microVision IDE[http://www.keil.com/arm/mdk.asp]
*Texas Instrument®’s Eclipse-based Code Composer Studio™[http://www.ti.com/tool/ccstudio].

The workshop labs are based on Code Composer Studio, which is free and fully functional when connected to the Connected LaunchPad board.

The workshop labs are constructed using TivaWare™[http://www.ti.com/lsds/ti/microcontroller/tiva_arm_cortex/c_series/tm4c_arm_cortex-m4/tools_software.page?DCMP=tivac-series&HQS=tivaware#software]. TivaWare is an extensive suite of license and royalty-free software designed to simplify and speed development of Tiva C Series (TM4C129x) based microcontroller applications.
TivaWare includes:

*the Peripheral Driver Library which&nbsp;is a set of functions for controlling the peripherals found on the Tiva C Series (TM4C129x) family of ARM Cortex-M microcontrollers. This library comes preprogrammed in the ROM memory of all TM4C devices.
*the TivaWare Graphics Library which is a set of graphics primitives and widgets for creating graphical user interfaces on TIVA C Series (TM4C129x) microcontroller-based boards that have a graphical display.
*The Sensor Library which includes an I2C master driver, APIs for easily communicating over the I2C bus and examples for using the sensors on the SensorHub BoosterPack[http://www.ti.com/tool/boostxl-senshub].

<span id="1393511282019S" style="display: none;">&nbsp;</span>

Expandability of the LaunchPad board is accomplished through its BoosterPack XL connectors. These connectors are backwards compatible with the original BoosterPack connectors. There are many BoosterPacks available through TI and third parties[http://processors.wiki.ti.com/index.php/BoosterPacks].

==BoosterPacks used in the workshop==

[[Image:Edu2-Top.jpg|left|thumb|100px|Educational BoosterPack MkII]]
*The Educational BoosterPack MK II[http://boosterpackdepot.info/wiki/index.php?title=Educational_BoosterPack_MK_II] for the ADC, PWM and I2C labs











[[Image:olimex.jpg|left|thumb|100px|Olimex 8x8 LED array]]
*A modified Olimex 8x8 LED array BoosterPack[https://www.olimex.com/Products/MSP430/Booster/MSP430-LED8x8-B00STERPACK/] for the SPI lab













[[Image:Kentec.jpg|left|thumb|100px|KenTec LCD Display]]
*The KenTec touchscreen LCD Boosterpack[http://www.newark.com/kentec-electronics/eb-lm4f120-l35/exp-board-lcd-boosterpack-stellaris/dp/48W2063?Ntt=EB-LM4F120-L35] for the graphics library lab








<br>

== Attend a Live Workshop ==

You can attend a live version of this workshop taught by an experienced Texas Instruments instructor. Sign up [http://focus.ti.com/docs/training/catalog/events/event.jhtml?sku=1DW213002 here.]

Because of the large amount of material in this workshop, chapters 2 through 16 are presented in video format. This allows each attendee to select the chapters/labs they are interested in and save the rest for later. The instructor will present the first chapter “live” and be present to answer questions and help attendees get the labs running throughout the day.
Experience with the C programming language, microcontroller programming and Integrated Development Environments, like Eclipse is very important.

You must bring your own 32 or 64-bit Windows XP , 7 or 8 laptop with a minimum of 2G free hard drive space and a minimum of 1G of RAM (more is better) to run labs. Before arriving, you must have the software below already installed. Installation steps are covered in detail in chapter one of the workshop workbook pdf.

'''You must bring a set of personal headphones or ear buds.'''

== Hardware Requirements  ==

To run the labs, you will need the following:

* A 32 or 64-bit Windows XP, Windows 7 or Windows 8 laptop with 2G or more of free hard drive space. 1G of RAM should be considered a minimum … more is better.
* A laptop with Wi-Fi is highly desirable
* If you are working the labs from home, a second monitor will make the process much easier. If you are attending a live workshop, you are welcome to bring one.
* If you are attending a live workshop, you will receive an evaluation board to take home; otherwise you need to purchase one.[http://www.ti.com/tool/ek-tm4c1294xl]
* If you are attending a live workshop, you will receive a Educational BoosterPack MK II[http://boosterpackdepot.info/wiki/index.php?title=Educational_BoosterPack_MK_II] to use, otherwise you will need to provide your own.
* If you are attending a live workshop, a digital multi-meter will be provided; otherwise you need to purchase one like the inexpensive version [http://www.harborfreight.com/catalogsearch/result?q=multimeter here]
* If you are attending a live workshop, you will receive a second A-male to micro-B-male USB cable to use. Otherwise, you will need to provide your own to complete the USB lab.
* If you are attending a live workshop, you will receive a Kentec 3.5” TFT LCD Touch Screen  (Part# EB-LM4F120-L35) [http://www.kentecdisplay.com/uploads/soft/Products_spec/EB-LM4F120-L35_UserGuide_04.pdf BoosterPack] to use. Otherwise, you will need to provide your own to complete the graphics library lab. You can purchase the BoosterPack directly from the [http://www.kentecdisplay.com manufacturer] or through [http://www.newark.com Newark] Electronics.
* If you are attending a live workshop, modified Olimex 8x8 LED BoosterPacks will be available for use. If you want to run this lab from home you will need to [http://www.mouser.com/new/olimex/olimexLED8x8/ obtain] and modify the board as detailed in the SPI lab.

== Software Requirements  ==

To run the labs, you will need the following:

* Code Composer Studio 6.0 or later[http://processors.wiki.ti.com/index.php/Download_CCS]
* TivaWare for C Series version 2.1.0.12573 or later [http://www.ti.com/tool/sw-tm4c]
* The LM Flash Programmer[http://www.ti.com/tool/lmflashprogrammer]
* The lab installation file found below in the Workshop Material section
* The workshop workbook file found below in the Workshop Material section.
* A terminal program like HyperTerminal (WinXP), [http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe PuTTY] or [http://ttssh2.sourceforge.jp/index.html.en Tera Term]
* The Windows side USB examples[http://www.ti.com/sw-usb-win]
* GIMP image manipulation tool[http://www.gimp.org/]

'''Complete instructions for downloading and installing this software can be found in Chapter 1 of the workbook '''

== Providing a Wired Ethernet Connection ==

Providing wired Ethernet connections for everyone in a live workshop is logistically difficult, so lab01's out-of-box cloud example is run as a demo. At home or the office you can easily connect to a wired Ethernet connection.

Creating a portable wired Ethernet connection can easily be done with software like Connectify HotSpot [http://www.connectify.me/hotspot]

== Workshop Material  ==

* The [http://software-dl.ti.com/trainingTTO/trainingTTO_public_sw/Tiva_CLP/CLP_Workbook.pdf workbook] pdf file
* The labs [http://software-dl.ti.com/trainingTTO/trainingTTO_public_sw/Tiva_CLP/TM4C1294CLPWorkshop-1.0.2-Setup.exe installation] file (if this file downloads without the exe filename extension, please rename the file to add it)
* The zipped PowerPoint [http://software-dl.ti.com/trainingTTO/trainingTTO_public_sw/Tiva_CLP/TM4C1294XL-Connected-LaunchPad.zip presentation]
* The [http://software-dl.ti.com/trainingTTO/trainingTTO_public_sw/Tiva_CLP/docs.zip Word doc] files used to create the workbook

== Videos ==

1. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_1qe8j32e&lang=en  Intro to TM4C Devices, LaunchPad and Cloud Services]

2. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_bzmja05t&lang=en Intro to Code Composer Studio]

3. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_hzbeqkop&lang=en Initialization, GPIO and TivaWare]

4. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_grc0rthc&lang=en Ethernet Port]

5. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_5w93ijug&lang=en Interrupts and the Timers]

6. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_pthj3mp6&lang=en ADC and the Educational Boosterpack]

7. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_wq1xsn7o&lang=en PWM and QEI]

8. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_6ui65zeb&lang=en I2C, SensorLib and GUI Composer]

9. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_ssucx6yr&lang=en SPI and the QSSI]

10. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_33yludp3&lang=en UART]

11. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_blma6w8n&lang=en USB]

12. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_slsyyszb&lang=en Memory, Security and the MPU]

13. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_uox5fnef&lang=en Floating Point Unit]

14. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_quir5bpa&lang=en DMA]

15. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_rak1ygc3&lang=en Low Power Modes]

16. [http://focus.ti.com/general/docs/video/Portal.tsp?entryid=0_2m2zf4ca&lang=en Graphics Library]

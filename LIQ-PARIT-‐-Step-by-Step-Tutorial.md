[![LIQ PARTI - Step-by-Step Tutorial](https://github.com/nickpetersen93/LIQ_PARTI/assets/86747820/dabad9c2-b2fa-4985-bda2-dcd8252508bd)](https://www.youtube.com/watch?v=k1wk4YVQ9fc "LIQ PARTI - Step-by-Step Tutorial - Click to Watch!")


# LIQ PARTI: Step-by-Step Tutorial


## Materials
Item | Manufacturer (Product #) | Distributor (Product #) | Qty. | Price/Unit ($USD) | Total ($USD)
-- | -- | -- | -- | -- | --
Arduino Mega 2560 Rev3 | Arduino (A000067) | Digi-Key (1050-1018-ND) | 1 | 48.40 | 48.40
2.8” Capacitive Touch Shield | Adafruit (1947) | Digi-Key (1528-1050-ND) | 1 | 44.95 | 44.95
Adafruit Data Logging Shield | Adafruit (1141) | Digi-Key (1528-1044-ND) | 1 | 13.95 | 13.95
Shield Stacking Headers for Arduino | Adafruit (85) | Digi-Key (1528-1074-ND) | 1 | 1.95 | 1.95
12.5mm 3V CR1220 Lithium Battery | Jauch Quartz (CR 1220 JAUCH SB) | Digi-Key (1908-CR1220JAUCHSB-ND) | 1 | 1.09 | 1.09
8GB microSD Card with Adapter | Adafruit (1294) | Adafruit (1294) | 1 | 9.95 | 9.95
MPR121 12-Key Capacitive Touch Sensor Breakout | Adafruit (1982) | Digi-Key (1528-1038-ND) | 3 | 7.95 | 23.85
12V 5A Switching Power Supply | Adafruit (352) | Digi-Key (1528-1664-ND) | 1 | 24.95 | 24.95
SparkFun RFID Qwiic Reader | SparkFun (SEN-15191) | Digi-Key (1568-SEN-15191-ND) | 2 | 21.5 | 43
RFID Reader ID-12LA (125 kHz) | SparkFun (SEN-11827) | Digi-Key (SEN-11827-ND) | 2 | 32.5 | 65
Premium Female/Male 'Extension' Jumper Wires - 20 x 6" | Adafruit (1954) | Digi-Key (1528-1964-ND) | 1 | 1.95 | 1.95
Flexible Qwiic Cable - 100mm | SparkFun (PRT-17259) | Digi-Key (1568-PRT-17259-ND) | 1 | 1.69 | 1.69
STEMMA QT / Qwiic JST SH 4-Pin Cable - 300mm long | Adafruit (5384) | Digi-Key (1528-5384-ND) | 2 | 1.25 | 2.5
Hook-up Wire Spool Set - 22AWG Stranded-Core - 6x25ft | Adafruit (3111) | Digi-Key (1528-1744-ND) | 1 | 19.95 | 19.95
Solid-Core Wire Spool - 25ft - 22AWG - Red | Adafruit (288) | Digi-Key (1528-1750-ND) | 1 | 2.95 | 2.95
Translucent Clear PRO Series PETG Filament - 2.85mm (1kg) (or equivalent) (~88g PER BOTTLE PAIR) | MatterHackers (M-A9A-GJF6) | MatterHackers (M-A9A-GJF6) | 1 | 55 | 55
Black PRO Series PETG Filament - 2.85mm (1kg) (or equivalent) (~275g PER DEVICE) | MatterHackers (M-M82-QGPE) | MatterHackers (M-M82-QGPE) | 1 | 55 | 55
MH Build Series PLA Filament - 2.85mm (1kg) (or equivalent) (~52g PER ARDUINO CASE) | MatterHackers (M-ZR7-0EQU) | MatterHackers(M-ZR7-0EQU) | 1 | 20.87 | 20.87
Food Safe Clear Epoxy Resin 35.2oz | ZDSpoxy (B07Q474BV1) | Amazon (zds1608) | 1 | 21.99 | 21.99
One-Hole Rubber Stoppers Size 5.5 – Pack of 28 (2 PER DEVICE) | Grainger (16ZD52) | Grainger (16ZD52) | 1 | 22.71 | 22.71
1.5” Straight Sipper Tube (custom order request) (2 PER DEVICE) | Ancare (OT-99) | Ancare (OT-99) | 2 | 1.77 | 3.54
¼” Conductive Copper Tape | Bertech (CFT-1/4) | Digi-Key (4393-CFT-1/4-ND) | 1 | 11.84 | 11.84
  |   |   |   |   |Total | *481.18

*Many of the materials listed above may used to make multiple LIQ PARTI systems, so the actual average cost per cage is ~$270.
 
### Tools for assembly
1. Glue gun & glue
1. Soldering gun & lead-free solder
1. Wire strippers/cutters
1. Forceps
1. Small Allen wrench or similar
1. Quad hands (optional)
 
## 3D Printing LIQ PARTI Components
All 3D printed components are made with PETG filament on an Ultimaker S5 printer. PETG has high strength, durability, chemical resistance, ease of use, and food-safe properties.
1. For all parts, we print with a 0.4AA print core at 250ºC with the Ultimaker CURA software.
   * To significantly reduce the need for support, print the “PARTI Base” at the 45º angle (with the angled entrance to the mouse tunnels on the plate). <img width="247" alt="image" src="https://github.com/nickpetersen93/LIQ_PARTI/assets/86747820/45f81320-97e0-4cdf-979e-d4b67046eeac">
   * On CURA, we use the “engineering - normal 0.15mm” recommended settings with supports (touching Buildplate only) and adhesion for everything except the bottles.
   * For the bottles we use the “engineering - normal 0.15mm” with some modifications in the custom settings to help reduce gaps in the plastic that may leak:
     *    Support: OFF
     *    Layer height: 0.2mm
     *    Line Width: 0.3mm
     *    Compensate Wall Overlaps: OFF
     *    Filter Out Tiny Gaps: OFF
     *    Print Thin Walls: ON
     *    Flow: 105%
     *    Enable Print Cooling: OFF
1. Users should determine what print settings work best for their 3D printer setup before printing a full LIQ PARTI set. A full set (one cage) includes:
   * 1x “PARTI Base”
   * 1x “PARTI Top” (with optional “PARTI Text” in a different color)
   * 1x “PARTI Back Cover”
   * 2x “PARTI Clip”
   * 2x “PARTI Bottle” (We recommend printing many extra)
   * 1x “PARTI Arduino Case Top” (with optional “PARTI Arduino Case Text” in a different color)
   * 1x “PARTI Arduino Case Bottom”
   * 1x “PARTI Arduino Hanging Clip”
   * 1x “Card Holder”
 
## LIQ PARTI Build Instructions
1. Data Logger Shield
   * On the backside of the Data Logger Shield, cut the connection between the CS pin solder pads.
   * Use a short jumper wire to connect pin CS and pin 7. Solder in place.
   * To install shield stacking headers to the data logger, first insert the headers onto the Touchscreen Shield.
   * Stack the Data Logger Shield on the Touchscreen Shield.
   * Secure with tape and solder each header pin.
   * Insert the final 2x3 header onto the Arduino Mega.
   * Detach the Data Logger from the Touchscreen and mount it onto the Arduino Mega.
   * Solder the pins in place.
   * Insert the coin battery into the Data Logger.
 
1. Touchscreen Shield
   * On the backside of the Touchscreen Shield, create a solder bridge across the backlite #5 solder pads.
   * Mount the Touchscreen shield onto the Data Logger (which should now already be mounted to the Arduino Mega).
   * If using an older model touchscreen shield without a Qwiic connector:
     *    Connect the Qwiic breadboard jumper cables to the Arduino. Black – GND, Red – 5V, Blue – pin 20, Yellow – pin 21.
     *    Secure with a bit of hot glue.
     *    Attach a Qwiic adapter to the end of the cable.
 
1. MPR121 Capacitive Sensor Board
   * LIQ PARTI uses one MPR121 12-channel capacitive sensor board per cage.
   * The MPR121 Board does not need to be modified.
   * Cut a pair of Male/Female jumper wires (Adafruit) in two parts. Cut one of the wire pairs to 4”, and the other pair to 2”, and strip the non-header ends.
   * Solder the stripped ends of each of the 2” wires to pins 0 and 1 on the MPR121 board.
   * To prevent wires from becoming detached, apply a layer of hot glue on their solder joints. Repeat on the backside of the sensor board.
   * For each sipper, cut a 3” x ¼” (~8cm x 1cm) piece of copper foil tape.
   * Mark the tape ¾” (~2cm) from one end.
   * Solder the stripped end of the 4” jumper wire in place with the tip of the wire on the marking.
   * To secure the copper tape to each sipper clip:
     *    Carefully fold the tape in half (adhesive side out).
     *    Remove the paper backing without bending the copper tape.
     *    Carefully insert the copper tape into the sipper clip.
     *    Using a small Allen wrench (or similar), firmly press the copper foil tape against the inner walls of the clip.
     *    Use a metal sipper to ensure the copper tape is adhered to the sipper insert.
 
1. RFID Readers & Arduino MEGA
   * Cut the “BUZZER” jumper on both RFID reader boards.
   * The I2C address of the RFID reader #1 (LEFT side) will remain unmodified.
   * To modify the I2C address of the RFID reader #2 (RIGHT side), create a solder bridge across the “ADR” pads.
   * Strip the ends of a 4” piece of red and black stranded wire.
   * Solder one end of the red wire to the “INT” pin on RFID Board #1 (LEFT), and solder one end of the black wire to the “INT” pin on RFID Board #2 (RIGHT).
   * Attach the other ends of the red and black wires to the corresponding color wires of a 2-pin connector with solder and shrink tubing.
   * Mount the ID-12LA RFID reader module onto the boards’ headers.
   * Strip the ends of a 1½” piece of red and black solid core wire (strip about 3/8”).
   * Cut the opposite pair of the 2-pin connector wire that was used for the RFID readers to about 5” in length.
   * Attach one end of the red and black wires to the corresponding color wires of a 2-pin connector with solder and shrink tubing.
   * Insert one end of the red wire into pin 18, and one end of the black wire into pin 19 on the Arduino MEGA. Secure with a bit of hot glue.
   * Using solid core wire, connect a ground wire to the Arduino GND pin. This will be used to ground the system during recordings, so make sure it is long enough to reach from the Arduino to the grounding source.
   * Insert the assembled Arduino into the 3D-printed case by aligning it to the plastic prongs.
   * Insert the hook into the opening of the case top.
   * While making sure all wires are exiting out the top part of the case, close the case by aligning the upper notches of the box and carefully pushing the lower notch while closing.
   * Insert the SD card into the Arduino.
 
1. Final Assembly
   * Connect the two RFID reader boards with a 10cm Qwiic cable.
   * String a 30cm Qwiic cable through the small opening in the PARTI Base on the left or right side of the sipper clip insert port and pull it through the larger opening in the center.
   * If strung through the right side, insert the Qwiic cable into the RIGHT RFID reader, and if strung through the left side, insert the Qwiic cable into the LEFT RFID reader.
   * With the ID-12LA module facing downward, carefully insert the RFID readers into the PARTI Base. It will be a tight fit.
     *    If the readers are a bit loose inside, you can squish a piece of foam or sponge between them to secure them in place.
   * Attach the free end of the 30cm Qwiic cable to one end of the MPR121 board and insert the board into the notches above the large opening with the sensor wires facing downward.
   * Insert the sipper clips into the PARTI Base with the rounded side facing down.
     *    (Optional) Use a small amount of hot glue or insert a small piece of foam between the clip prongs to secure them in place.
   * Connect the corresponding headers from the clips to the headers soldered to the MPR121 board.
   * Organize the loose cables.
   * Connect a 30cm Qwiic cable to the other end of the MPR121 board.
   * Hot glue the top rack to the device base.
     *    Clean up any excess glue if necessary.
   * Thread the loose Qwiic cable (from the MPR121 board) and the 2-pin connector (from the RFID readers) through the PARTI Top rack.
   * While ensuring all the wires are secure, close the PARTI Base using the Back Cover by aligning the prongs on either side.
 
1. Bottles
   * 3D printed bottles are coated internally with food-safe epoxy resin to prevent leaks from occurring 
([ZDSChem Epoxy FDA Food Grade Certificate 2022 from SGS (PDF)](https://github.com/nickpetersen93/LIQ_HD/files/10889273/ZDSChem.Epoxy.FDA.Food.Grade.Certificate2022.pdf)). 
   * In a well-ventilated space, carefully measure equal volumes of part A and part B.
   * Combine 1:1 parts A and B in a disposable container.
   * Mix until fully incorporated, about 2 minutes. Be careful not to produce bubbles.
   * Carefully pour the resin mixture into the bottle and coat all inner surfaces.
   * Use the remaining mixture to coat more bottles.
   * Allow the resin to cure for at least 24 hours (best to wait 72 hours).
     *    It is best to allow the bottles to cure with the flat side down. If bottles are left to cure with the opening facing down, the resin will pool at the bottle rim and make it difficult to insert the rubber stopped when cured.
   * Wash with soap and water before use.
1. Arduino Software Installation
   * To upload the code, download the Arduino IDE (https://www.arduino.cc/en/software) and install the necessary libraries from the toolbar (Sketch > Include Library > Manage Libraries…).
     *    Adafruit_GFX
     *    RTClib
     *    Adafruit_MPR121
     *    Adafruit_ILI9341
     *    Adafruit_FT6206
     *    SparkFun_Qwiic_Rfid
   * Download the LIQ PARTI Arduino Code (https://github.com/nickpetersen93/LIQ_PARTI).
   * Move the folder to your main Arduino project director folder (usually Documents/Arduino).
   * Double-click on any .ino file in the folder to open the code in the Arduino IDE. Alternatively, open directly from the Arduino IDE.
     *    Important: The folder name must match the name of the main .ino file (i.e. “LIQ_PARTI_Ardunio_Mega.ino”) for the code to open properly.
   * Plug in the Arduino using the USB-B cable.
   * In the “Tools” menu, ensure the correct board, processor, and port are selected.
   * Upload the code.
   * LIQ PARTI is now ready for use. Repeat the entire process to create devices for more cages.
 
## Using LIQ PARTI
### Setup
1. LIQ PARTI devices have been optimized for use in Lab Products mouse cages and ventilated racks.
   * First, insert each device on the front lip of the cage. Ensure the wires are not trapped.
   * Insert each bottle. Be sure to align each metal sipper fully within the sipper clips.
   * Hang the Arduino case on the outside of the cage by hanging the hook on the gap either on the left or right side of the PARTI top rack.
   * Place the metal food rack in the cage and firmly close the lid. Be careful to not pinch the wires.
   * Connect the 2-pin connector from the RFID readers to the Arduino 2-pin connector.
   * Connect the loose Qwiic cable to the Qwiic port on the left side of the touchscreen.
   * Excess wire can be tucked behind the Arduino case for convenience.
   * Secure the cage information to the front with the 3D-printed cage card holder.
   * Insert each cage into the ventilated rack.
1. Plug in the DC power supply to a nearby outlet.
   * Capacitive sensors are susceptible to electrical noise, so it is recommended to secure the power cable away from any of the LIQ PARTI wires.
   * If using multiple cages with PARTI systems, use a DC power splitter to connect them to power.
1. Secure the exposed ground wire to the grounding source, such as the metal rack.
   * NOTE: If multiple Arduinos are connected to the same power supply, only 1 system needs to be grounded with the grounding wire.
 
### Touchscreen Interface
1. Settings
   * Tap on the cogwheel icon to change the settings.
   * The date and time are automatically synced to your computer at the time of upload.
     *    To edit, tap on the unit to change and tap “C” to clear.
     *    Input the new value and tap “OK”.
     *    Tap save to return to the settings menu.
   * The touchscreen backlight will automatically dim during the animal's dark cycle.
     *    For example, a reverse 12 hour/12 hour light cycle that starts at 6:00 PM would have lights on at “18” and lights off at “6”. Default settings can be changed in the Arduino code.
   * The preloaded capacitive sensor thresholds should be confirmed by the user.
     *    Increase the touch threshold and release threshold to decrease the touch and release sensitivities.
     *    The sensors will calibrate at the start of each recording.
   * Users may choose to have sensors auto-recalibrate every 24 hours.
     *    It is best to choose a time when animals are at least active (during the light cycle).
     *    Sensors will recalibrate once only if there have been no licks within “X” amount of seconds.
   * Users have the option to turn on and off recording parameters.
     *    Bout Number (number of drinking bouts)
     *    Bout Duration (length in time in milliseconds of drinking bouts)
     *    Bout Lick Number (number of licks occurring only during bouts)
     *    Bout Lick Duration (contact time in milliseconds on the sipper only during bouts)
   * The drinking data are logged by bout, meaning each bout is logged with a timestamp, and synced to the SD card every 10 minutes.
     *    Users may choose to change these intervals.
   * Tap “Save” to return to the main menu.
     *    Tapping “Reset” will only reset the settings on that specific page to the default values.
1. Recording
   * Before starting the recording, tap the side of the experimental bottle (sucrose, ethanol, etc.)
   * Tap “START!” to begin recording.
   * Sensors will calibrate at the start of each recording.
     *    The baseline tracking and sensor calibration have been optimized, so it is OK if mice are currently drinking when starting the program, but note that the current bout will likely not be accurately recorded.
   * The recording screen shows the cumulative link number for each sipper during the recording.
     *    Tap “Refresh” to update the values.
   * Tap “Pause” to temporarily stop the recording.
     *    While paused, users may safely remove the SD card for data transfer.
     *    Reinsert the card before tapping “Resume”.
   * Sensors will recalibrate again upon resuming.
   * Tap “Save & Quit” to sync any unsaved data to the SD card and stop the recording.
   * Tapping “Eject SD” allows the user to safely remove the SD card.
     *    Reinsert the SD card and tap “Mount SD” before starting the next recording.
 
## RFID Scanner
The RFID Scanner includes an Arduino MEGA, a touchscreen shield (either the resistive touch or capacitive touch 2.8” TFT shield will work), and an RFID reader (Qwiic board and ID-12LA module).
1. Mount the touchscreen shield to the Arduino MEGA and wire the RFID board and reader as shown in the wiring diagram.
<img width="700" alt="RFID reader wiring diagram" src="https://github.com/nickpetersen93/LIQ_PARTI/assets/86747820/2858c9e6-7b7f-4e76-aa84-94c60a52eaa9">

1. Upload the RFID_Reader.ino Arduino code.
1. Insert into the 3D printed case.
1. Plug in the Arduino to a power supply (5V-12V will work).
1. The scanner can now be used to read 125kHz RFID tags!

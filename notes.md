# Intro
  * Get general programming level, if anybody has never programmed before adjust
    accordingly (e.g. no functions?)
  * Make sure everybody has a laptop and USB-C cable, buddy up if not

# Basic Arduino Info
  * Embedded system, first made for teaching/art/hacking projects
  * Open source, lots of support, good community
  * Super-expandable, show exampls
  * Now owned by Qualcomm, future murky

# Downloading the IDE
  * https://www.arduino.cc/en/software, choose your platform I prefer .zip
  * Additional info at https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE
  * sudo usermod -a -G dialout $USER

# Basic IDE funtionality
  * File -> Examples -> 01.Basics -> Blink
    * Comments
    * 'setup' and 'loop' methods
    * GPIO discussion
    * what is LED_BUILTIN
    * pinMode: making an input or output
    * digitalWrite: outputing a value
    * delay: pause and wait
  * File -> New Sketch

# Adding support for ESP32-S3
  * Open IDE, choose 'board manager'
  * Search for esp32-s3 -> 'exp32 by Espressif Systems'

# Connecting the board
  * Serial communication primer, Serial-over-USB
  * /dev or comm port

# Uploading the example sketch
  * Tools -> Board select 'ESP32S3 Dev Module'
  * Lots of other things in 'Tools' can be ignored for now, 'Port' is important
  * 'Compile' button
  * Add a change to 'Blink' that breaks it
  * 'Upload' button

# Add serial output
  * Serial.begin() and baud discussion
  * Serial.print() and Serial.println()
  * Update 'Blink' to print when it turns the LED on or off
  * Turning on the serial console
  * Reading is probably too complicated for this class (
    read/readStringUntil/readBytesUntil, plus atoi et cetera)

# I2C
  * Inter-Integrated circuit Communication
  * SDA -> data, SCL -> clock
  * Lots of devices supported, low-level Wire library discussion

# Our specific I2C sensor: AHT10
  * Let the professionals do the work: AHT library from Adafruit
    * Library manager -> search for 'AHTX0' -> install
    * Note the change to 'Examples'
      * Discuss 'adafruit_aht_test.ino'
  * Sketch -> Include Library -> 'Adafruit AHTX0'
    * Create an Adafruit_AHTX0 object, discuss global versus local vars?
      * .begin() method
      * .getEvent() method
  * Add a new function. Skip this if we have any non-programmers because
    functions may be too complicated
    * 'void PrintTempAndHumidity()'

# WiFi
  * ESP32 has it built in: big win, but what to do with it?
  * Credentials
    * I propose adding a "wifi_credentials.h" file with the SSID and
      WIFI_PASSWORD #defines to avoid accidentally sharing the .ino file (I add
      it to .gitignore). Skip this if we have any non-programmers because
      #include may be too complicated
  * How do we determine the address of the device using DHCP?
    * Check the router?
      * Doesn't work if you can't get access to it
    * Serial.print() ?
      * Doesn't help if the console isn't connected
    * Blink the LED with the digits of the last octet (assuming IPV4 and /24)?
      * Find hundreds value -> blink that number of times, sleep 1 second, repeat
        with tens and ones values
      * Tedious, and what do with a '0' value?
    * avahi-browse -a --resolve -t
      * If your network looks like mine, it's needle-in-a-haystack time
      * 'WiFi.setHostname()' can help here
  * Web stuff; I think the lambda implementation is 'easier' to understand if we
    want to hand-wave over some stuff (but maybe that's just the way my mind
    works), may be too complicated for beginners
    *   ESP8266WebServer *server = new ESP8266WebServer(80);
        server->on("/", [&aht]() { /* get temp/humidity from aht, format output */ });
        server->begin();
        while (true) {
          server->handleClient();
        }

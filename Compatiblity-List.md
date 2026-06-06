# Projects using APRSdroid

## Hardware 
 
### Bluetooth SPP based KISS TNCs

 * Radtel RT-660

 * BTech UV-Pro / Vero VR-N76 / Vero VR-N7500 / BTech GMRS-Pro

 * [Kenwood TH-D7 2.0 with Bluetooth module](http://ok1djo.howto.cz/wordpress/?p=44) ([Video](http://www.youtube.com/watch?v=AwpWiogHo0o), [Gallery](http://ok1djo.howto.cz/wordpress/?p=91))

 * [ICom D-Star gateway using ATMEGA and BTM-222 bluetooth module](http://www.kh-gps.de/ser2bt.htm) (German)

 * [TinyTrak 4 with Bluetooth daughterboard](http://vk7hse.hobby-site.org/blog/2011/11/tinytrak4-bluetooth/)

 * [Battery-powered Bluetooth KISS TNC](http://www.mobilinkd.com/) created by Rob wx9o / Mobilinkd, [buy now](http://mobilinkd.myshopify.com/)
  
 * KV4P, now works. It exposes a Serial TNC port and aprsdroid picks it up automatically

### Sound Card Interfaces (AFSK)

**Attention**: while the sound card interface is the  most inexpensive way to connect APRSdroid to a real radio, it has several drawbacks compared to Bluetooth TNCs:
 * Higher battery usage (the CPU must be running all the time to decode the audio stream; this is still less than GPS though)
 * Lacking shielding: the audio cable is a **direct electrical connection** between your phone and your multi-watt RF emitter. **This could kill your Android!**
 * Accidental transmission of Android sounds - every sound that your Android plays (low battery, chat notification, etc) might be transmitted by your radio on the busy APRS frequency!

That being said, here are the sound card interface projects:
 * [Very detailed Howto for Wouxun/Baofeng, with APRSdroid configuration](http://www.wcares.org/?page_id=2677)
 * [Sound cable to UV-3R](http://www.aprs.cz/index.php?option=com_content&view=article&id=217%3Aaprsdroid-a-uv-3r&catid=46%3Amobilni-zarizeni&Itemid=1) (Czech)
 * [English forum writeup of UV-3R setup (no schematics)](http://www.4x4ham.com/showthread.php?2078-APRS-with-just-an-Android-phone-and-an-HT-that-supports-VOX)
 * [Cable for connecting APRSdroid to a Baofeng UV-82 Radio (APRS via RF)](https://willbradley.name/2015/08/09/aprs-via-rf-cable-for-connecting-aprsdroid-to-a-baofeng-radio/) minimal cable with two resistors

### USB Interfaces

**Attention**: The USB cable is a **direct electrical connection** between your phone and your multi-watt RF emitter. **This could kill your Android!**

 * [PicoAPRS - world's smallest APRS transceiver](http://www.db1nto.de/)
 * [Arduino Nano v3.0 + microAPRS firmware in KISS mode](https://yt7fms.wordpress.com/2015/12/29/aprsdroid-microaprs/)
 * USB2RIG - Digirig clone. Works exactly like an original digirig using the same cable pinout as standard. Can be purchased from aliexpress among other sellers

### Firmware

 * Alternative Firmware for Lora devices. Has KISS TNC compatibility. https://github.com/richonguzman/LoRa_APRS_Tracker

### Software
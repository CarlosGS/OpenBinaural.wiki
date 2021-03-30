# OpenBinaural assembly instructions

**Updates:**
- Please note the below information might be outdated and better alternatives could be available.
- Build tip: Simply removing the TL072 op-amp from its socket, turns the stereo microphone amplifier into a regulated attenuator circuit. This can actually yield better sound quality (since the electret mics already have an integrated amplifier) so we advise removing the TL072.
- If you have a GoPro camera, [click here for the simplified instructions](#if-you-have-a-gopro-you-dont-need-the-amplifier-circuit).

Bill of materials
--
**Note:** download files with "right click -> save as"
* 3D printed **ear models**: left ([STL](https://github.com/carlosgs/OpenBinaural/raw/master/binaural_mic_left.stl)) & right ([STL](https://github.com/carlosgs/OpenBinaural/raw/master/binaural_mic_right.stl))
* **Middle support**: either laser cutted ([DXF](https://github.com/carlosgs/OpenBinaural/raw/master/wood_support.dxf)) or 3D printed ([STL](https://github.com/carlosgs/OpenBinaural/raw/master/wood_support_assembled.stl))
* **Metal insert for the tripod** (1/4" to 3/8" convert screw). [You can find it in eBay](http://www.ebay.com/sch/i.html?_nkw=1%2F4"+to+3%2F8"+convert+screw)
* **x6 M3 screws, length 10mm**
* **x6 M3 nuts**
* x1 3D printed **potentiometer knob** ([STL](https://github.com/carlosgs/OpenBinaural/raw/master/potentiometer_knob.stl))
* x1 [**Stereo microphone amplifier**](https://github.com/carlosgs/OpenBinaural/tree/master/Electronics) ([Schematic](https://github.com/carlosgs/OpenBinaural/raw/master/Electronics/stereo_mic_amplifier.pdf), [Layout](https://github.com/carlosgs/OpenBinaural/raw/master/Electronics/pictures/stereo_mic_amplifier_layout.png), [Photolith PDF](https://github.com/carlosgs/OpenBinaural/raw/master/Electronics/Gerber/stereo_mic_amplifier-B_Cu.pdf), [Gerber](https://github.com/carlosgs/OpenBinaural/tree/master/Electronics/Gerber)):
 * x2 Electret microphone capsule (I used the [**POM-5238P-R**](http://www.puiaudio.com/product-detail.aspx?categoryId=4&partnumber=POM-5238P-R) but most will work)
 * x1 **Power switch**
 * x1 **5mm LED diode**
 * x1 **3.5mm Stereo jack connector**
 * Shielded **stereo audio cable** (1 meter)
 * Thin & flexible **stranded copper wire** (spare pieces)
 * **9V battery** (please think of the environment and use rechargeable ones ^^)
 * x1 **1N4001** diode
 * x1 **TL072** operational amplifier
 * x1 **A100k dual potentiometer** ([eBay](http://www.ebay.com/sch/items/?_nkw=A100k+dual&_sacat=&_ex_kw=&_mPrRngCbx=1&_udlo=&_udhi=&_sop=12&_fpos=&_fspt=1&_sadis=&LH_CAds=&rmvSB=true))

```
Resistors:
    x4 100k (or 75k)
    x3 13.7k (or 13k)
    x2 50 Ohm (or 51 Ohm)
Capacitors:
    x1 100nF
    x1 22uF
    x5 2.2uF
    x2 15pF
```

**Required tools:** Soldering iron, hot glue gun, screwdriver  


Assembly of the stereo microphone amplifier
--
The circuit we are about to build amplifies the signal from the microphone capsules into gain-controlled [line level](https://en.wikipedia.org/wiki/Line_level) that can be plugged into a camera or other recording devices.  

The circuit has been tested with the POM-5238P-R microphone capsules:  
<http://www.puiaudio.com/product-detail.aspx?categoryId=4&partnumber=POM-5238P-R>  

First step is to obtain the PCB. You can [either etch](http://fritzing.org/learning/tutorials/pcb-production-tutorials/diy-pcb-etching/) it with the photolith ([PDF](https://github.com/carlosgs/OpenBinaural/raw/master/Electronics/Gerber/stereo_mic_amplifier-B_Cu.pdf)), or [mill it](http://www.instructables.com/id/Make-your-own-PCBs-on-an-inexpensive-desktop-CNC-m/) with the [gerber and gcode files](https://github.com/carlosgs/OpenBinaural/tree/master/Electronics/Gerber/).  
![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/Electronics/pictures/stereo_mic_amp_pcbs.jpg)

Then solder the components according to the following guide. Use the [schematic](https://github.com/carlosgs/OpenBinaural/raw/master/Electronics/stereo_mic_amplifier.pdf) or [layout](https://github.com/carlosgs/OpenBinaural/raw/master/Electronics/pictures/stereo_mic_amplifier_layout.png) if you have any doubts.

![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/Electronics/pictures/stereo_mic_amplifier_assembly_steps.jpg)

**Note:** Remember to solder the power switch between the 9V battery connector and the amplifier circuit.  

Lout, GND and Rout must be connected to the 3.5mm jack as follows:  

![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/Electronics/pictures/jack_connector.jpg)
([image source](http://www.akitarescueoftulsa.com/balanced-audio-wiring-diagram/))

The POM-5238P-R microphone capsules have the polarity shown in the figure:

![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/Electronics/pictures/mic_polarity.jpg)

After soldering all the wires, the result will look like this:

![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/Electronics/pictures/stereo_mic_amplifier_assembled1.jpg)

The wires have been glued in place to minimize strain in the connections.

Integration with the 3D printed parts
--
Now you can add the tripod metal insert ([eBay](http://www.ebay.com/sch/i.html?_nkw=1%2F4"+to+3%2F8"+convert+screw)) into the 3D printed ear support:  
![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/pictures/tripod_mount.jpg)  
**Assembly tip:** You can use a soldering iron to heat the part and screw it very tightly into the plastic.  

Next you need to screw in the power switch and glue the microphones in place. I've used a hot-glue gun, if you do, make sure the microphones are not obstructed by the glue!!
![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/pictures/mic_placement.jpg)
![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/pictures/earCanal_detail.png)

Finally you can screw the potentiometer in place, that will hold the electronic board without glue.
![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/pictures/OpenBinaural_electronics_3.jpg)
The battery connector is glued to the wooden support.
![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/pictures/OpenBinaural_electronics.jpg)
You can use some more glue to fix the main audio wire.
![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/pictures/OpenBinaural_electronics_2.jpg)

You did it! Congratulations!! :D Now you can plug it into the "line in" connector in your computer and record super cool binaural audio (we recommend the free software [Audacity](http://www.audacityteam.org/)).  
![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/pictures/OpenBinaural.jpg)
Please send me pictures of your build! I'd love to see it!! :-)

If you have a GoPro you don't need the amplifier circuit
--
There is a simple way to use the microphones without the amplifier circuit, plugging them into the GoPro USB-mini connector:  

![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/pictures/GoPro_pins_In_for_stereo_audio_by_Philippe_Benaim.jpg)

![](https://raw.githubusercontent.com/carlosgs/OpenBinaural/master/pictures/OpenBinaural_GoPro_by_Philippe_Benaim.jpg)

Pictures by Philippe Benaim (Thank you!!!).


Author & license  
--
Author: Carlos Garcia Saura 
License: CC-BY-SA (<http://creativecommons.org/licenses/by-sa/4.0/>)  


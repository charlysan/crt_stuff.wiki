## Introduction

Hitachi CPT-1420R is a PAL-N/M & NTSC 14" TV set that has RF and composite video input.

From [CPT-1420R Schematics](https://github.com/charlysan/crt_stuff/blob/main/docs/Hitachi%20CPT-1420R%20Schematic.pdf) we can see that this set uses [Sanyo LA7680](https://github.com/charlysan/crt_stuff/blob/main/docs/LA7680.PDF) Signal Processor IC.
Chroma In (pin 40) gets filtered signal from Composite Video IN + Color Control, passing through C503 decoupling capacitor (0.01uF):

<p align="center">
  <img width="60%" src="./img/hitachi_cpt1420R/schem_p40.png">
</p>

## Injecting Chroma Signal From S-Video

To inject Chroma signal from S-Video we can remove C503 capacitor, and add a SPDT toggle switch that would allow you to switch from S-Video Chroma Input to Chroma signal filtered out from Video IN (point B). 
Luma signal can be connected straight to Video IN. The circuit would look like this:

<p align="center">
  <img width="60%" src="./img/hitachi_cpt1420R/schem.png">
</p>

I also added a 75 ohms resistor from Chroma to GND as suggested in Datasheet.
You could also use the extra 3 spare pins of the SPDT switch to toggle Composite Video IN off/on, but as this involved cutting the Video In cable, I decided not to do it; this means that you will not be able to have both signals connected at the same time (S-Video + Composite Video).

## Adding S-Video connector

S-Video connector and toggle switch can be easily added to the rear part of the TV just by drilling two extra holes:

<p align="center">
  <img width="60%" src="./img/hitachi_cpt1420R/rear.jpg">
</p>

## Testing

I've plugged Chroma+Luma signals from C64 and the colors look nice and crisp:

<p align="center">
  <img width="60%" src="./img/hitachi_cpt1420R/c64.png">
</p>

<p align="center">
  <img width="60%" src="./img/hitachi_cpt1420R/duck.jpg">
</p>

<p align="center">
  <img width="60%" src="./img/hitachi_cpt1420R/gag.jpg">
</p>


## References

Inspired by [S-video mod for Sony KV-9PT40 (Sanyo LA7672 Jungle)](https://shmups.system11.org/viewtopic.php?t=70894)
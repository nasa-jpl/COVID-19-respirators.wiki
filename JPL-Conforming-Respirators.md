# 3. Design 3: JPL Conforming Respirators
## Overview:
<a href="https://github.com/nasa-jpl/COVID-19-respirators/tree/master/design3-conforming/STL_Files/"><img src="https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/etc/download.png" width="40" height="40"/>Download STL files</a><br/>
Using flexible filament this design is focused on conforming to a wide range of faces and fast printing. This means fewer sizes are needed to comfortably seal to the range of human face dimensions.
  
![figs/d3-f1.PNG](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f1.PNG)

This comes in two styles, Fast Vase and Low Profile Vase variations shown below. Each of these can use a single or double filter adapter is shown below. Depending on size these prints range from 30 minutes with a 1.2 mm nozzle and up to 4.5 hours with a traditional 0.4 mm nozzle.

![figs/d3-f1.1.PNG](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f1.1.PNG)

### Fast Vase Print Single Filter:
  ![figs/d3-f12.png](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f2.png)

### Low Profile Vase Single Filter Variation:
  ![figs/d3-f3.png](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f3.png)

### Low Profile Dual Filter:
  ![figs/d3-f4.png](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f4.png)
  
## Tools Required
 * FDM 3D Printer (direct drive preferred, larger nozzle size preferred)
 * Scissors / Small cutters

## Materials Required
  * Facial Interface: 3D printer filament (Ninjatek Cheetah TPU, Polymaker Polyflex, Matterhackers Pro TPU)
  * Adapter: 3 D printer filament (PETG, PLA or ABS or other rigid filament.)
  * Straps: 3⁄8”-1⁄2” Elastic Bands (sewing elastic, rubber bands or string can also be used)
  * Component seals: Contact solid grip shelf liner, dense foam or rubber sheet.

## Bill of Materials
| Component|Qty|Manufacturing method|
|---|---|---|
|Facial Interface |1|3D printed|
|Cartridge Adapter|1|3D printed|
|Seals|1-2|Hand-cut|
|Straps|1|Hand-cut|

## Directions:
  1. If using existing files measure your menton-sellion (m) length. 

![figs/d3-f1.png](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d2-f4.png)

If you would like to design a custom fit take the measurements of your face per the illustration and fill in the table below.
  <table>
  <tr>
    <td colspan="4">Choose units (mm preferred)</td>
  </tr>
  <tr>
   <td>Measurements</td>
   <td>&nbsp;</td>
   <td>&nbsp;</td>
   <td>&nbsp;</td>
  </tr>
  <tr>
   <td>Nasal Contour</td>
   <td>&nbsp;</td>
   <td>&nbsp;</td>
   <td>&nbsp;</td>
  </tr>
  <tr>
   <td>Menton-sellion length(m)</td>
   <td>&nbsp;</td>
   <td>&nbsp;</td>
   <td>&nbsp;</td>
  </tr>
  <tr>
   <td>Bigonial breadth(n)</td>
   <td>&nbsp;</td>
   <td>&nbsp;</td>
   <td>&nbsp;</td>
  </tr>
</table>

2. Choose an existing STL based off of menton-sellion length:
 <table>
  <tr>
    <td>Size</td>
    <td>STL</td>
  </tr>
 <tr>
   <td>9-10cm</td>
   <td>Invert S.stl</td>
  </tr>
  <tr>
   <td>10-12 cm</td>
   <td>Invert M.stl</td>
  </tr>
   <tr>
   <td>12-13 cm</td>
   <td>Invert L.stl</td>
  </tr>
 </table>
  
Or modify cad appropriately:
![figs/d3-f5.png](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f5.png)

3. 3D Print respirator
If there is a flat bottom to the design always orient that to the print bed. To avoid layer gaps and stringing it is recommended that you print a single part with no other parts on the printer bed. 
 If using a Taz 6 with the Moarstruder use the profile below and click the spirilize option in special modes.  If using a traditional 0.4 printer use the profiles below or these guidelines. Recommended print settings; 5 perimeters,5 top and 5 bottom layers @ 0.20mm layer height with a 0.40mm nozzle. If available use “Extra perimeters if needed”,”Cross perimeter avoidance”,”Thin wall detection” on slicer application. Then follow filament manufacturer guidelines for material print setting. Faster print times may be achieved with a larger nozzle but this design and settings are intended for most common 3D printer configuration.
For ease of printing here are the print profiles for Cheetah TPU filament on the TAZ 6 with Moarstruder and the Prusa. More profiles and materials to come.

<table>
   <tr>
    <td>Printer</td>
    <td>Nozzle Size</td>
    <td>Material</td>
    <td>Profile File Name</td>
    <td>Comments</td>
 </tr>
 <tr>
  <td>Taz 6</td>
  <td>1.2</td>
  <td>Cheetah</td>
  <td>Cheetah Moar Vase Profile.curaprofile</td>
  <td>In special modes click spiralize outer contour</td>
 </tr>
 <tr>
  <td>Taz 6</td>
  <td>1.2</td>
  <td>Matterhackers Pro TPU</td>
  <td>Pro TPU Moar Vase Profile.curaprofile</td>
  <td>In special modes click spiralize outer contour. Use Tune on the printer</td>
 </tr>
 <tr>
  <td>Prusa</td>
  <td>0.4</td>
  <td>Cheetah</td>
  <td>Cheetah - TPU.ini</td>
 </tr>
 <tr>
  <td>Prusa</td>
  <td>0.8</td>
  <td>Cheetah</td>
  <td>Cheetah 0.8 - TPU.ini</td>
 </tr>
</table>

4. 3D Print cartridge adapter and accessories

<table>
 <tr>
  <td>STL</td>
  <td>QTY</td>
  <td>File Name</td>
 </tr>
 <tr>
  <td>Single Cartridge Adapter</td>
  <td>1x</td>
  <td>Low Profile Filter Adapter</td>
 </tr>
 <tr>
  <td>Double Cartridge Adaptor</td>
  <td>1x</td>
  <td>Wide Double Filter Adaptor 3.stl</td>
</table>

These can be printed out of your favorite rigid filament.

5. Cut seals and headbands
Cut circular seals for your adapter as shown: Foam or shelf liner material works well as a seal.

Foam or shelf liner material works well as a seal. This is available on Amazon or at your local home improvement store. A good technique is to cut out a slightly oversize square, fold two corners together then cut a half circle out of the doubled over material that is slightly larger than the printed outer diameter of the adapter. Fold the circle in half and repeat this operation slightly undersized to the inner ring diameter. Stretch the newly made seal over the inner ring and flatten. Modify if necessary.

![figs/d3-f6.PNG](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f6.PNG)

Cut sewing elastic and tie as shown:

Measure a length of elastic one and a half times the circumference of your head and cut. Thread the elastic through the outer loops making a full closed loop as shown and tie the ends together.

![figs/d3-f7.PNG](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f7.PNG)

6. Assemble pieces and test:

Align the small tooth on the adapter to face the top of the mask and press through the hole in the mask pushing until the adapter is flush to the mask face.

![figs/d3-f8.PNG](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f8.PNG)

The pegs of the adapter only take the cartridge in one orientation, align the pieces as shown and twist to seal together.

![figs/d3-f9.PNG](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f9.PNG)

Place the bottom loop over your head and settle down on the back of your neck as shown. Place the mask on your face and pull elastic directly away from you until you feel a firm but not tight pull from the bottom loop. Move the top loop over your head until it rests securely as shown. If necessary tie a new knot to make the elastic loop shorter tightening the fit. Ensure as you breath in the mask tightens against your face and the incoming air only comes through the filter. Also make sure the air does not escape out the edges when you breath out. If air is transferring any way except through the filter try tightening the strap and/or reorienting the mask on your face. If this remains an issue try a different size.

![figs/d3-f10.PNG](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d3-f10.PNG)


### Videos
* **Design:** The JPL designer of the 3D printable COVID-19 Conforming Respirator describes the design and the journey that led to the current design.
https://youtu.be/HgvieKNDlfU


<a href="#3-design-3-jpl-conforming-respirators"><img src="https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/etc/1024px-Go-top.svg.png" width="40" height="40"/>Return to Top</a>

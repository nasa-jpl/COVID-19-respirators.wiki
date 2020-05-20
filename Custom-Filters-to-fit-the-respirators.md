# 4. Design 4: Custom Filters for respirators
## Overview:
<a href="https://github.com/nasa-jpl/COVID-19-respirators/tree/master/design4-filters/STL_Files/"><img src="https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/etc/download.png" width="40" height="40"/>Download STL files</a><br/> 
Because there is a critical shortage of commercial respirator filters, the JPL team designed, built, and tested custom filters with the respirators. This section describes how to build those.

The filter media can either be Commercial Off The Shelf (COTS) filter cartridges, like the P100 filter, or they can be home-built filters that either use N95 material or HEPA filter material. We don't recommend you cut up a N95 mask to make other filters as this degrades its filter capabilities. We have been testing the performance of different HEPA filters from hardware stores to demonstrate how well they filter out particles. Additionally, it was found during testing that small flat filter material pieces did not provide sufficient filter surface area causing high breathing resistance and reducing filter effectiveness. Consequently, the custom filter cartridges described here utilize a pleated filter material design to significantly increase the filter surface area to make it easier to breathe and provide optimized filtration.

## Custom Filter Cartridge - 3M Compatible:
![figs/d4-f1.png](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d4-f1.png)
A custom filter cartridge was designed to both be compatible with 3M style interface and allow the use of alternate filter materials, such as HEPA vacuum bags. It is intended that future cartridge designs will provide compatibility with other brands.

## Printed Parts:
* 1x Filter Base
    * Material - PLA or PETG
    * Print Settings - 0.2 mm layer height, 3 perimeters, 0.45 mm line width, 10% infill
    * Notes - Is printed with additional perimeter to reduce the likelihood of porous side walls.
* 1x Filter Cover - 
    * Material - PLA or PETG
    * Print Settings - Normal print settings.
    * Notes - None.

## Other:
 * 2x HEPA Filter Cloth​ - Reference designs respirator designs 2 &3 for instructions on cutting the foam ring seals.
 * 4x #4 x 3⁄8” Flat Head Wood or Sheet Metal Screws - These can commonly be found at larger hardware stores in the fastener section.

## Assembly (see pictures below to go with the text):
 1. Cut two sheets of the filter cloth to a size of approximately 84x138 mm (3.31”x5.43”).
 2. Create 13mm (1⁄2”) pleats in the filter cloth. The small 3mm ends should also be folded. Taking care with this step makes the rest go more smoothly.
 3. Insert the two pleated filter cloths into the filter base.
 4. Ensure that the filter cloth is fully seated. Using a small screwdriver to push the valleys of the filter into the frame helps with this.
 5. Insert the filter cover to clamp the filter cloth.
 6. Check that the exhaust channels are not blocked by excess filter material. If the channels are blocked remove the cover; trim a small amount from the filter cloth; and then replace the cover.
 7. Secure the filter cover with four #6 flat head wood screws.
 
 ![figs/d4-f2.png](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d4-f2.png)
 
## Integrated Filter Cartridge - Design 1 Filter:
The integrated filter cartridge utilizes the same pleated design and is assembled in the same manner as the 3M compatible version but in the size package directly compatible with Design1’s flexible face seal. Please reference the section above for materials, components, and additional assembly details.

### Assembly (see pictures below to go with the text):
Cartridge assembly follows the same process as the 3M compatible cartridge. A condensed version is described below:
 1. Fold two 61x190 mm (2.4”x7.5”) layers of filter material with 13 mm (1⁄2”) pleats.
 2. Insert pleated filter material into the filter cartridge base.
 3. Attach cover and fixture in place with four #6 flat head screws.
  ![figs/d4-f3.png](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/d4-f3.png)

***
# Snap Filters  
<a href="https://github.com/nasa-jpl/COVID-19-respirators/tree/master/design4-filters/STL_Files/"><img src="https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/etc/download.png" width="40" height="40"/>Download STL files</a><br/>  
![figs/SnapOverview.png](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/SnapOverview.png)  
 
New louver cover reduces sound blockage and eliminates the need for a locking lid reducing print time.  

Snap Filters have self-locking features that do not require any additional hardware for assembly. Just insert the filter media of your choice (.025"-.035" working thickness) and Snap... lock the seal. The body assembly is more robust to retain its mechanical locking properties and because of this, it may have a longer print time than screw shut type filters. Check out the video link on the bottom of the page for assembly instructions. 


 
![figs/SnapMoldels.png](https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/SnapModels.png) 

Configurations available for this series are:
* Dual Small Commercial Fit- For use with dual side filter mask configurations.   
    Effective filtration area 140cm2 each. 
* Single Large Commercial Fit- For use with single front mask configurations.   
    Effective filtration area 220cm2.
* Custom Integrated- For use with masks with integrated filter lip.   
    Effective filtration area 220cm2.

Locking lip can be configured with full solid splatter cover or open cover you can slip a flat layer of filter material to protect filters from spattering while minimizing sound blockage.  

**Part list and STL file name for each configuration:**

* **Dual Small**
  * SnapSmallFilterHousing  
  * SnapSmallFilterLockingLid  
  * SnapSmallFilterRetainer  
  
* **Single Large**
  * SnapLargeFilterHousing  
  * SnapLargeFilterLockingLid  
  * SnapLargeFilterRetainer  

* **Integrated**
  * SnapIntegratedFilterHousing  
  * SnapIntegratedFilterRetainer
  * SnapIntegratedLockingLid  
  * SnapIntegratedMaskLock  
  * SnapIntegretedLockingLidOpen (Replaces: SnapIntegratedLockingLid eliminates sound obstruction but exposes filter media)  
  * SnapIntegratedLockingLidDimondLayout  (Replaces: SnapIntegratedLockingLid for diamond layout.)
  * SnapIntegratedLockingLidDimondLayoutOpen (Replaces: SnapIntegratedLockingLid eliminates sound obstruction but exposes filter media for diamond layout.)  

* **Louver Small**
  * SnapLouverSmallFilterHousing  
  * SnapLouverSmallFilterRetainerWithLock  

* **Louver Large**
  * SnapLouverLargeFilterHousing  
  * SnapLouverLargeFilterRetainerWithLock  

* **Louver Integrated**
  * SnapLouverIntegratedFilterHousing  
  * SnapLouverIntegratedFilterRetainerWithLock  
  * SnapLouverIntegratedMaskLock  
  * SnapLouverIntegratedFilterHousingDiamondLayout (Replaces: SnapLouverIntegratedFilterHousing  for diamond layout.)
 
### Videos
* How to assemble a snap filter for 3D printable respirators for COVID-19 by JPL
 https://youtu.be/1vwm6cVOomg

## Change Log  

* 5/19/2020  
  * Added louver Snap Filter  
  * Added filtration area to snap overview
* 5/18/2020
  * Added an updated integrated filter cover ("stl_Resp_Peform-Integrated_Filter_L_Cover-Res") with a thin resonator plate that reduces the muffling effect and improves speech clarity.
* 5/12/2020
  * Added Snap Filters 
* 05/01/2020
  * Added stl files for a large version of the integrated filter design. The large version has 46% more filter surface area (144 cm2) and a thin resonator plate on the filter cover to reduce the muffling effect when speaking.



<a href="#4-design-4-custom-filters-to-fit-the-respirators"><img src="https://raw.githubusercontent.com/nasa-jpl/COVID-19-respirators/master/figs/etc/1024px-Go-top.svg.png" width="40" height="40"/>Return to Top</a>



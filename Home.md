## Import CityGML

This is a [Blender](https://www.blender.org/) addon to import geometry (only geometry) from 3d city models encoded in CityGML files.
It was started by Dealga McArdle ([zeffii](https://github.com/zeffii/)) in 2015 as [io_cityGML_basic](https://github.com/zeffii/io_cityGML_basicis) addon for Blender 2.7, in 2020 was updated for 2.8 and 2.9.

There can be much non-geometrical information in CityGML files, for example materials, textures, building part classifications (wall, roof, floor, furniture), number of floors, roof type, adresses, ocupancy and much more. Properties can be assigned to objects (buiilding, road, tunel) or parts (wall, roof), or geometry (solids, polygons, triangles). There is no limitation in amount of information stored in CityGML file and there was no intention to import more than geometry.

## Functionality
Addon imports geometry from CityGML file (or files) as one mesh/object (per file).

## Installation

1. Download [this](https://github.com/ppaawweeuu/Import_CityGML/) repository as zip (through GitHub this can be done through the `Clone or download` > `Download ZIP` green button).

2. Run `Blender` and go to `Edit > Preferences > Add-ons` and press the `Install...` button.

3. Select the downloaded ZIP and press `Install Add-on from File...`.

4. Enable the plugin from the list, by ticking the empty box next to the add-on's name. (Optional: If this is an update, un-tick and tick again the plugin to reload it!)

## Features:
 
 - IO menu item (import cityGML .xml)
 - imports all geometry as one object
 - imports gml:posList and lists of gml:pos tags
 - object&mesh name = imported file name
 - imports ground triangles (if any)
 - imports into current collection
 - multiple file import
 - exeption handling if xml file has no geometry
 - console progress info
 - import scale dialog
 - origin point dialog
 - recalculate viewport clipping dialog

basic means basic :)

![image](https://cloud.githubusercontent.com/assets/619340/11531034/fb9bf4cc-98f9-11e5-856f-64ea4c78e3cd.png)



## Requirements

- Blender Version >=2.80

## Testing Datasets

You can find sample datasets at the official [CityJSON](https://www.cityjson.org/datasets/#datasets-converted-from-citygml) website. In case you have 3D City Model datasets encoded in CityGML you can use the free [Conversion Tool](https://www.cityjson.org/help/users/conversion/) to convert to and from CityGML and CityJSON.

Trying to import really big datasets such as `New York` will take several minutes because of the amount of information contained. With the rest sample CityJSON files everything should work noticeably faster. Depending on your machine, it could take some seconds up to few minutes minute to import the 3D City Model. 

## Installation

1. Download this repository as zip (through GitHub this can be done through the `Clone or download` > `Download ZIP` button).

2. Run `Blender` and go to `Edit > Preferences > Add-ons` and press the `Install...` button.

3. Select the downloaded ZIP and press `Install Add-on from File...`.

4. Enable the plugin from the list, by ticking the empty box next to the add-on's name. (Optional: If this is an update, un-tick and tick again the plugin to reload it!)

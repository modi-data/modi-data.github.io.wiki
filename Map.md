# Introduction
The map uses the [Openlayers](https://openlayers.org/) library which also provides maps for free (unlike apple and google maps). It is very flexible and relatively straight forward to use once you understand how it works. A map is build up from different 'layers', these layers contain different parts of information about the map. A carefully crafted layer can be quite a powerful way to communicate information to the user.

## Usage
A map consist of 2 components: a div and some js.

![image](https://github.com/modi-data/modi-data.github.io/assets/27429421/fe99408e-4e49-45c6-a4d9-69e68662dc9e)

At its core a map is quite simple. It contains a layer, which contains the tiles of the map itself. And it contains a view, which is how we look at the map.

![image](https://github.com/modi-data/modi-data.github.io/assets/27429421/5ddb966a-b182-44fc-bf0f-588c40081655)

We can add a new layer to our map. On this layer we can add markers to show certain locations on the map. Add the layer that contains all the markers:

![image](https://github.com/modi-data/modi-data.github.io/assets/27429421/d03ab401-eead-4d3b-9e46-f83a7fb52869)

A marker:

![image](https://github.com/modi-data/modi-data.github.io/assets/27429421/18b0a7ed-0081-4571-818c-dc4a72b5c3e9)

Add a new marker to the map:

![image](https://github.com/modi-data/modi-data.github.io/assets/27429421/53c7b882-85d8-44b1-9b2f-bf515ee72df8)



#### Popup
Our custom map can also optionally show a popup when a marker is clicked. The popup will appear above the marker.

![image](https://github.com/modi-data/modi-data.github.io/assets/27429421/2c077d30-d82a-427f-9bd6-54058c570063)

Popup:

![image](https://github.com/modi-data/modi-data.github.io/assets/27429421/45cd108c-5f37-4787-b369-442648e133ec)

We need to manually set the content of the popup with some js.

Some other features:
If our custom map has markers enabled and it is clicked with a button other than the left mouse button, it sets the value of an input div with id = 'locationID' to the location where the map was clicked. This way the user can easily set a location without needing to manualy write the location.

## Future
A significant amount of metadata might not have a clearly defined location were its data was recorded. Some data might have been recorded on a network of roads, in multiple different regions or at arbitrary places. This means that we can not show a specific "correct" location on the map were such a dataset was recorded. The map could instead show regions where data was recorded instead of locations, however it's unclear if this a viable option. There might however be use cases were a map and the ability to search by location is usefull. A client might want to have the metadata of all the datasets recorder on a certain road.
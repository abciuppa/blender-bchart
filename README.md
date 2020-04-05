Bchart
========

**Bchart** is the best way to show your data in awesome simple animated charts.

5+ 2D chart types (and variants):
========
Chart elements
![Image](images/Chart.jpg)


More to come, 2D and 3D.



Main features:
========
-	Import .csv data into Blender and create/remove charts.
-	Change chart type at anytime.
-	Tweak more than 30 parameters to create the best looking chart ever.
-	The chart has an origin point to move, rotate and scale it.
-	Add animation in one click.


Anatomy of a chart:
========

Chart elements
![Image](images/chart.jpg)

## Chart elements
1. plot area
2. x and y axis
3. dataset
4. legend
5. animation properties


### Interface

Main panel
![Image](images/main_panel.jpg)


### Chart settings
- auto draw
- draw chart
- chart type
- import all system fonts


### Chart
Customized chart properties, like:
- chart rotation
- chart size
- stacked/unstacked
- value/percent
- y range
- y steps
- [...]


### Chart area
- axis color
- axis visibility
- step line lenght
- step line thickness
- grid color
- grid visibility
- background color
- global font type
- global font size

Label settings (x label title, x labels, y label title, y labels)
- x/y axis names
- location offset
- rotation offset
- decimal lenght
- custom font color, type and size


### Legend
- toggle visibility
- location (top, bottom, left, right)
- alignment (top, bottom, center, left, right)
- location offset
- rotation offset
- bounding box visibility
- bounding box width
- legend labels vertical/horizontal spacing
- legend line vertical offset
- custom font color, type and size


## Chart dataset
- foreach data column set the data type/function (none, dataset, x labels, y labels)
- stroke and fill color for dataset type
- stroke thickness
- labels visibility
- labels alignment (top, center, bottom)
- location offsets
- rotation offsets
- decimal position
- custom font color, type and size


## Animation
- toggle animation on/off
- start/end frames
- toggle data labels animation on/off
- from global/local zero (bar only)
- dataset linked (pie only)
- clockwise/counterclockwise (pie only)


Data structure:
========

Data has to be organized in column. Each column represents a dataset: first line contains the name of the dataset, then each subsequent row ca be populated with data.
The first collumn on the left will be considered as 'X axis' data; but another column can be chosen at any time in the add-on settings.
The name of the .csv file is used as the name of the chart.




























Be careful:
========
- chart creation can require some time when plotting big datasets or when making animations. Be patient and save often.



Links and contacts:
========
Purchase:
-   [Gumroad](https://gumroad.com/l/btodo)
-   [BlenderMarket](https://blendermarket.com/products/btodo)

Docs:
-   [Project page](https://gitlab.com/abciuppa/blender-btodo)
-   [Documentation](https://gitlab.com/abciuppa/blender-btodo/wikis/Documentation)

Contacts
-   abciuppa@gmail.com
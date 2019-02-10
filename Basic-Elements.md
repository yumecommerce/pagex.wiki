Basic elements are sections, containers, rows, and columns. Since Pagex is fully based on Bootstrap, elements like containers, rows, and columns have some predefined style. For containers it is max. width, margins, and paddings, for rows negative margins and for columns there is predefined paddings. 

Bootstrap is a mobile-first framework which makes Pagex also mobile first. That means all settings you are editing in elements will be added for all devices then if you need to specify a different setting for tablets you switch to tablet media query option and set different settings. Now mobiles are gonna have one option and tablets another option and all other viewports which are bigger that tablet are going to inherit tablet options. 


### Sections
Section by default have viewport width (if no it means theme template which is applied for current page has a container which is not set as full width) 

Sections can be set with an absolute or fixed position. This option will be useful mostly for header layouts but also it can be applied for custom pages with Pagex Blank Template which do not have default header and footer layouts.

Also, you can set top and bottom dividers. Dividers are SVG graphics some of them can be resized some of them must keep initial proportion to prevent deformation of SVG pattern.


### Containers
The container has only one option which allows adding a full-width class. Remember that container still have its initial predefined CSS padding.
 

### Row
Following Bootstrap rules here you can find only basic options for row element. You are able to set horizontal and vertical alignment for columns. Also, No Gutters option can help remove initial style from a row and all child columns.


### Column
You can control width, order, alignment, and offsets of columns.  

**Width**  
* Basic - column takes all space which is left in a row. If a row has only columns with Basic width all columns will be set with the same width based on the number of columns in a row. 
* Auto - column will equal the width of its content. Also, columns with auto width can have Width and Max. Width parameters from the Design tab section.
* 1-12 - pretty standard 12 columns Bootstrap grid, where 12 = 100%, 6 = 50% and 1 = 1/12 = 0.08% of row width.

**Order**  
The order is a very useful feature when you need to change the visual order of columns depending on viewport width. For example, set the logo in the center and menu on the left for mobile devices but for desktops move column with logo to left and set menu to right. Such a trick can be easily made by changing the order of columns.

**Self Alignment**  
While row can control vertical alignment option for all columns at the same time each column can have its own vertical alignment parameter.

**Offsetting**  
Offsetting can help move column horizontally and vertically by sticking it to the edge or centring it. Note that column cannot have offset if no available spaces left in a row.

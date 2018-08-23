
# SLU Researcher WordPress Multisite User Guide

## TOC:

* [Theme Settings](#theme-general-settings)
* [Page Headers and Jumbotrons](#page-options)
* [Sections](#sections)
  * [Section with Columns](#section-with-columns)
  * [Component Block](#component-block)
* Extras
  * [Custom Classes](#custom-classes)

## Theme General Settings
In the Theme Settings page you will find global theme controls that display a logo, choose the color scheme of the them as well as the typeface. The Google map and social network links are controlled here as well.  

* **Logo**: Upload or choose a logo file from the Media Library to display your brand in the header and footer of the site
* **Typeface**: Choose from a predefined list of fonts 
* **Theme Color**: Choose from a predefined list of colors
* **Google Maps API Key**: The theme comes ready to go with a key, but this field should be updated with your own key.
* **Global Phone** and **Global Email**: are inserted strategically throughout the theme but managed here so you only have to update this information in one place 
* **Pre-footer Buttons**: Add buttons by clicking the _Add Footer Button_ button, choose the destination and enter text for the button
* **Social Links**: Choose the social network (this will determine the icon used on the website), then enter the URL for your profile
* **Address**: Entering your address will generate a Google map which is used in various places throughout the theme

## Custom Page Sections
There are two main options for creating a page with layouts: 

* [Page Options](#page-options)
* [Sections](#sections)

Page Options contains two header types.  
Sections is where the page content is created.

### Page Options
Within Page Options are two types of page headers. First is what's known as a Jumbotron...

#### Header Jumbotron
A jumbotron which is a large image-based banner with or without text and a call to action button, and can be either full-width of the page or wrap within the page's container. To enable a Jumbotron in the header, toggle the *Use Header Jumbotron* button to *Yes*. The placement of the jumbotron will appear between the Header/Navigation and the Page Title Header and Page Content.  
This reveals the **Header Jumbotron** repeater, which if more than one jumbotron are added it will create a carousel of the jumbotrons. 

* **Header Jumbotron Width**: Sets the width to be full-width or in the container (`Wrap or Full-width`)
* Add an image for the background by selecting or uploading a file under **Background Image**
* **Jumbotron Copy or Button**: If your jumbotron should have copy or a button, choose *Yes* under this toggle.
* Set your color scheme and align the text vertically and horizontally relevant to the background image with the alignment options. 
* The text editor content can be edited with rich text, including semantic headings, lists, hyperlinks, etc.
* If your jumbotron should have a button as a call to action, choose *Yes* under the **Jumbotron Button** toggle
* Complete the button details, including text, color, style, path, etc.

![Jumbotron Header](https://www.dropbox.com/s/9p4ns66yx2v40z9/Header_Jumbotron.gif?dl=1)

#### Page Header
The Page Header is found as an option for every page. This is a more traditional page header which outputs the page title in an `h1` tag for a proper semantic heading. The additional options let you set the container width, have a background color or image, control alignment, and to override the default WordPress page title with unique copy.

* **Page Header Width**: Choose to wrap the Page Header in the page container or to make it full-width of the browser window.
* **Page Header Theme**: Sets the text to either a dark grey or white.
* **Page Header Override**: Overrides the default page title for the Page Header
* **Page Header Text Alignment**: Sets the text alignment to either left, center, or right
* **Page Header Background Color**: Uses a color picker to set a background for the page header
* **Page Header Background Image**: Sets a background image for the page header

----

### Sections
Multiple sections can be added to create the layout of a page after the Page Options.  
Click the _Add Section_ button to get started.
![Add Section](https://www.dropbox.com/s/8dgpsta9swpo5aj/Sections-add-section.png?dl=1)
Choose between Section with Columns or Component Block.  

Options are to create a section with a row of columns, or to create a section with components of different types.  
When a section is added the following options can be set:

* **Section Width**: Determine if Section is Full-width or wrapped in the Container width.
* **Section Background Color** & **Section Background Image**: Set the background color and/or add a background image by uploading an image or choosing from the Media Library
* **Custom Class**: See [Custom Classes](#custom-classes) below for more information on its use

#### **SECTION WITH COLUMNS**

#### Section Columns
In a grid layout, content must be placed within columns. **Column Width** indicates the number of columns you’d like to use out of the possible 12 per row. So, if you want three equal-width columns across, you can create three columns and use `4` as the width for each.  

A column can contain several pieces of content

* Click the _Add Column_ button to add a column to the section.
* **Column Width**: Choose a column width by using the range slider 
* Click the _Add Content Type_ button to start creating your layout

![Create Columns](https://www.dropbox.com/s/4aa4fzpjombi96b/Section_Columns.gif?dl=1)
_This .gif shows a two column section with content and a button in the first column and an image in the second_

##### **CONTENT TYPES**

###### **Section Content**  
A Section Content is simply a WYSIWYG editor, but with added benefit of choosing Paragraph Columns from a select menu. **Paragraph Columns** split a paragraph into multi columns like a newspaper. Text will automatically fill the columns, like so:
![Paragraph Columns](https://www.dropbox.com/s/sxsh3308nqkz50v/paragraph-columns.png?dl=1)  

###### **Button**  
A button, or multiple, can be added to a single column. Enter the text for the button in **Button Text**, then choose a size, small to large. **Button Color** has several colors, each serving its own semantic purpose, with a few extras thrown in for more control. You can choose for the button to serve up a file or to simply link to a page or external link. **Button Block** will create block level buttons—those that span the full width of a parent. To position multiple buttons side-by-side, create multiple buttons, each with `Inline` as the value. If a button is Inline, you can still shift alignment here (left, center, right) with **Button Alignment**.

###### **Google Map**
Insert a Google Map into a column. It's that easy.

###### **Social Icons**
Social Icons will pull the Social Links from [Theme Settings](#theme-general-settings) and output a list of social icons which link to the associated social network. **Social Heading** simly adds a heading above the icons.

###### **Full-width Image**
Image will fit 100% width of the column and automatically set the height accordingly. This image will be responsive.

###### **Blockquote**
A pre-styled blockquote. 

#### **COMPONENT BLOCK**

----

## Extras

#### Custom Classes
A recurring field thoughout most components in the theme is **Custom Class**. This field allows the developers to insert a class that can be leveraged for custom styles, layouts, etc. 





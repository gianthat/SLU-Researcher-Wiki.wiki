# SLU Researcher WordPress Multisite User Guide

## TOC:

* [Theme Settings](#theme-general-settings)
* [Page Headers and Jumbotrons](#page-options)
* Page Columns
* Page Component Blocks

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
There are two main options for building out a custom page layout.
* [Page Options](#page-options)
* [Sections](#sections)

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
Options are to create a section with a row of columns, or to create a section with components of different types.

## 

## Theme development

* Run `yarn` from the theme directory to install dependencies
* Update `resources/assets/config.json` settings:
  * `devUrl` should reflect your local development hostname
  * `publicPath` should reflect your WordPress folder structure (`/wp-content/themes/sage` for non-[Bedrock](https://roots.io/bedrock/) installs)

### Build commands

* `yarn run start` — Compile assets when file changes are made, start Browsersync session
* `yarn run build` — Compile and optimize the files in your assets directory
* `yarn run build:production` — Compile assets for production

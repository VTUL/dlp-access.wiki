## Library Homepage
### Title
The title is displayed over the cover image.  It should probably be no longer than 40 characters.  See the Cover Image section to see title examples.
### Cover Image
This is a mandatory element whose purpose is to create a visually engaging homepage, immediately highlight the content of the collection, and individualize the homepages for each digital library. The file size must be less than 600 KB to allow quick page loading.  Compressed JPEGs work well. Images will need to fit an 1110px x 450px space. Images with different dimensions will automatically be zoomed in and cropped. The image could be an item from the digital library, a solid color, or a custom graphic. Please keep in mind that the image will be automatically darkened so that the title of the digital library will be readable as an overlay of the image. 

Images must conform to the [Image sizes](https://github.com/VTUL/dlp-access/wiki/Image-sizes) guidelines. 

Please provide:

* An image file (JPEG or PNG), max size 600 KB. *Please name this file "cover_image"*.
* Alternative text for the image

Examples:
![Example of cover image](images/swvaHome2_crop.png)
![Example of solid color cover image](images/swvaHome3_crop.png)

### Homepage statement
The statement is a mandatory element and is intended to provide a brief introduction to the collection on the homepage. An optional heading can appear above the statement. If no heading is provided, then only the statement will appear.

Please provide:

* Statement text
* Heading text (optional)

Examples:
![Example of statement without heading](images/homeStatement1.png)
![Example of statement with heading](images/homeStatement2.png)

### Featured Items
This optional section highlights 12 items from the digital library. Each block in the section will display the item's image and the first four lines of text from the title which fit in the block. Longer titles will be automatically truncated with an ellipses.

Please provide (for each item):

* An image file (JPEG or PNG), max size 600 KB. *Please name each file "featured_item1", "featured_item2", etc.*
* Title for the item
* Link to item on the production site (i.e. https://iawa.lib.vt.edu/archive/4610h699)

Example:
![Example of featured items section](images/featuredItems.png)

### Multimedia section
The multimedia section is optional and provides a space to highlight related video content.

Please provide:

* Heading text
* Statement text
* iframe embed code (i.e. <iframe src=\"https://www.youtube.com/embed/8fswmAtvCqI\" frameborder=\"0\" allow=\"accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture\" allowfullscreen></iframe>) *Note, please remove any dimensions from the iframe code if they are automatically generated.*
* Link URL (for button)

Example:
![Example of multimedia section](images/multimediaSection.png)

### Sponsors
This optional section acknowledges affiliated sponsors or collaborating entities by displaying their logos. There is currently no limit for the number of sponsor logos this section can display.

Please provide:

* An image file (JPEG or PNG), max size 600 KB. *Please name each file "sponsor1", "sponsor2", etc.*
* Alternative text for the image
* Link URL for the organization's website

Example:
![Example of sponsors section](images/sponsors.png)

### Collection Highlights
This optional section is used to highlight four categories of items within the collection. Categories consist of any group of items that can be obtained through a search of the collection using specific search terms and a search filter. For example, in the image provided below, the first category can be obtained by searching for "Travel sketches" with a filter of "type". The caption text for each block is configured separately from the search terms.

Please provide (for each category):

* An image file (JPEG or PNG), max size 600 KB. *Please name each file "highlight1", "highlight2", etc.*
* Caption text for the block
* Search terms
* Filter
* Number of items that the search returns

Example:
![Example of collection highlights section](images/collectionHighlights.png)

### Site Color
Each digital library has the option to define a highlight color for the site. To define a highlight color, please provide the hexadecimal code for the color. If no custom highlight color is defined, then the highlight color will default to maroon (#861f41). At this time only one highlight color per digital library is able to be applied.

Please provide:

* Hexadecimal code for the color (i.e. #861f41)

Examples:
![Example of words and icons with custom site color](images/siteColor1.png)
![Example of words and icons default site color](images/siteColor2.png)

## Ancillary Pages
The DLP can host ancillary pages not central to digital collection access.  The general process is:

1. Identify the pages and their titles that you'll need and communicate those to Digital Libraries
1. Create an HTML page with the desired content
1. Please name the html files using the following guidelines: 1.) The filename should match the title of the page, 2.) It should be written in all lowercase, 3.) Use a dash ( - ) to separate words. For example, people.html, get-involved.html, digital-preservation.html.
1. Submit the HTML pages and images to the specified Github repository and directory pre-production branch
1. Digital Libraries will regularly review and optionally merge the pre-production branch to production for deployment to the live site

See this example of an [HTML include](https://github.com/VTUL/VTDLP-siteconfig/blob/dev/configs/html/iawa_about.html) and this example of the [resulting DLP page](https://iawa.lib.vt.edu/about). 

Ancillary Page Editors will need to make a [4Help Request](https://www.google.com/url?q=https%3A%2F%2F4help.vt.edu%2Fsp%3Fid%3Dsc_category%26sys_id%3Dfbe7bac0dbf45bc01c1e86171b961973&sa=D&sntz=1&usg=AFQjCNFxYAVV-_CHHg5V3GFxyK7j7OwH2A) to be added to the [DLD-Stakeholders Github group](https://github.com/orgs/VTUL/teams/dld-stakeholders/).

### Acceptable Ancillary Page Content
Ancillary pages are those that are not access pages for digital collections and items, but are closely related to the purpose of the Digital Library.  They should provide context about the Digital Library, its policies, or guidelines.  There are more appropriate platforms for staff pages, departmental pages, and the like, conversations about which are better directed to the [Web Strategy Committee](https://sites.google.com/a/vt.edu/university-libraries-intranet/committees-and-teams/web-strategy-team).

### The following are the required ancillary pages:

#### About Page
This page displays information about the digital library.

Please provide:

* Text or HTML file *Please name this file "about.html".*

#### Permissions Page
This page displays information regarding the terms/permissions for usage of materials in the digital library. This section can also include optional downloadable materials, such as permission forms.

Please provide:

* Text or HTML file *Please name this file "terms.html".*
* Link URL for download (optional)

#### Contact Information
This information will appear in a sidebar on both the About and Permissions pages and lets users know how they can contact someone about the digital library. Multiple contacts can be included.

Please provide (for each contact):

* Contact's title
* Email
* Group
* Department
* Street Address
* City, State and Zip
* Phone number

## Domain Name
Digital Libraries will require a domain name.  Some examples include iawa.lib.vt.edu (International Archive of Women in Architecture) and swva.lib.vt.edu (Southwest Virginia Digital Archives).  Domain names will need to be submitted to and approved by the [Web Strategy Committee](https://sites.google.com/a/vt.edu/university-libraries-intranet/committees-and-teams/web-strategy-team).

## Customization Not Covered Herein
The DLP aims to support reasonable and supportable customization while ensuring that the base template(s) remain manageable on an aggregate level so that each template may still inherit changes from the common template.  We welcome requests for further customization and will consider them based on the criteria in the following list.  Please note that these criteria also influence scheduling or work, but that scheduling is also influenced by other factors.

### Criteria for Considering Additional Customization
1. How widely used do we expect this customization to be?  The more widely adopted we can expect a feature to be, the more likely it is to be implemented.  We want our limited resources to be used to support the features with the greatest impact.
1. How necessary is this feature to the user experience?  If a collection is dependent on specialized features that can't be replicated to a reasonable degree with existing functionality, it's more likely to be implemented.
1. What is the difficulty of implementing and maintaining this customization?  Features that are easier to implement and maintain are more likely to be implemented.
Every sitemap need to have configuration in Sitecore. Follow these steps to create new sitemap configuration.

1. Go to `/sitecore/system/Modules/Dynamic Sitemap XML` branch in Sitecore

2. Create there new item based on template **General Configuration**. Name of this item must be equal to site name in Web.config. By default there is an item with name Website

![Configurations](https://raw.githubusercontent.com/reokzk/Sitecore.SharedSource.DynamicSitemap/master/Documentation/Images/Configuration 1.png?raw=true&v=2)

3. In this item we can configure several things:
 * **Search Engines** – engines to which sitemap will be sent
 * **Included Templates** – templates which will be included in sitemap
 * **Excluded Items** – items which will be excluded from sitemap
 * **Excluded Paths** – whole paths that will be excluded from sitemap
 * **Root Item** – root item for site content – e.g. Home item
 * **Sitemap File Name** – file name for generated sitemap. By default file name looks like `sitemap-sitename-language.xml`, e.g. `sitemap-website-en.xml`
 * **Server Host** – host that will replace default host name in links
 * **Default Change Frequency** – value that will be used by default for element <changefreq>. If this field is empty – that element won’t be added.
 * **Default Priority** - value that will be used by default for element <priority>. If this field is empty – that element won’t be added.

4. Beneath **General Configuration** item we can specify additional configurations:

**Change Frequency Definitions** – these are definitions for specifying `<changefreq>` element. There are two types of definition:
 
 ![ChangeFrequency](https://raw.githubusercontent.com/reokzk/Sitecore.SharedSource.DynamicSitemap/master/Documentation/Images/ChangeFrequency.png?raw=true)

  * **Change Frequency For Items** – here we can specify which items will have selected change frequency value

![ChangeFrequencyForItems](https://raw.githubusercontent.com/reokzk/Sitecore.SharedSource.DynamicSitemap/master/Documentation/Images/ChangeFrequencyForItems.png?raw=true)

  * **Change Frequency For Templates** – here we can specify which templates will have selected change frequency value:

![ChangeFrequencyForTemplates](https://raw.githubusercontent.com/reokzk/Sitecore.SharedSource.DynamicSitemap/master/Documentation/Images/ChangeFrequencyForTemplates.png?raw=true)

**Priority Definitions** – similarly to change frequency, we can specify definitions for `<priority>` element. There are two types of definition

![PriorityDefinitions](https://raw.githubusercontent.com/reokzk/Sitecore.SharedSource.DynamicSitemap/master/Documentation/Images/PriorityDefinitions.png?raw=true)
 
  * **Priority For Items** - here we can specify which items will have selected priority value

![PriorityForItems](https://raw.githubusercontent.com/reokzk/Sitecore.SharedSource.DynamicSitemap/master/Documentation/Images/PriorityForItems.png?raw=true) 


  * **Priority For Templates** - here we can specify which templates will have selected priority value

![PriorityForTemplates](https://raw.githubusercontent.com/reokzk/Sitecore.SharedSource.DynamicSitemap/master/Documentation/Images/PriorityForTemplates.png?raw=true)

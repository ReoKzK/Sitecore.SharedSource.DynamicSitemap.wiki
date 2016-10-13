By default sitemap is rebuilt at `publish:end` event:

```xml
<event name="publish:end">
    <handler type="Sitecore.SharedSource.DynamicSitemap.DynamicSitemapGenerator, Sitecore.SharedSource.DynamicSitemap" method="RegenerateSitemap" />
</event>
```

For Content Management/Content Delivery separated environments it will be good idea to also add `publish:end:remote` event, for rebuilding sitemap at remote CD server:

```xml
<event name="publish:end:remote">
    <handler type="Sitecore.SharedSource.DynamicSitemap.DynamicSitemapGenerator, Sitecore.SharedSource.DynamicSitemap" method="RegenerateSitemap" />
</event>
```
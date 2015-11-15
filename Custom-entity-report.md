** 
this contents will be moved to http://github.com/molgenis/molgenis.org 
**

# Entity report
You can enable the display of entity reports in the data explorer by setting the runtime property `plugin.dataexplorer.rowClickable` to `true`.

## Freemarker Template
By default, the entity report will be generated using the generic template [`view-entityreport-generic-default.ftl`](https://github.com/molgenis/molgenis/blob/master/molgenis-dataexplorer/src/main/resources/templates/view-entityreport-generic-default.ftl). You can customize this entity report for specific entities by adding Freemarker Templates for those entity. You'll need write permission for the entity Freemarker Template to do this. 

1. In the top menu, go to Entities, Freemarker Template.
2. Push the plus icon.
3. The Name is `view-entityreport-specific-<the entity name>.ftl`. So for an entity named `ASE`, the Freemarker Template containing the entity report should be named `view-entityreport-specific-ASE.ftl`
4. The Value is a [Freemarker](http://freemarker.org/) Template specifying the contents of the report.

The HTML you specify in the template will be shown in a modal dialog, so you'll usually want to add a header, a body, and a footer:

```html
<#-- modal header -->			
<div class="modal-header">
    <button type="button" class="close" data-dismiss="modal" aria-hidden="true">&times;</button>
    <h4 class="modal-title"><#-- Custom entity report title goes here --></h4>
</div>

<#-- modal body -->
<div class="modal-body">
    <#-- Custom entity report contents go here -->
</div>
	
<#-- modal footer -->
<div class="modal-footer">
    <button type="button" class="btn btn-default" data-dismiss="modal">close</button>
</div>
```

### Entity details
The model will contain
 * a variable named `entity` of type [`org.molgenis.data.Entity`](https://github.com/molgenis/molgenis/blob/master/molgenis-data/src/main/java/org/molgenis/data/Entity.java) 
 * a variable named `entityMetadata` of type [`org.molgenis.data.EntityMetaData`](https://github.com/molgenis/molgenis/blob/master/molgenis-data/src/main/java/org/molgenis/data/EntityMetaData.java)
which you can use to specify the contents of your template.

* To display the value of one of the entity's attributes value, use `${entity.getString("<the attribute name>")}`.
* To make a conditional check on the actual value of an attribute, use `<#if entity.get("P_Value") == 0>...</#if>`.
* You can follow references to other entities: `<#list entity.getEntities("Genes") as gene>...</#list>` will iterate over all Genes. In between the list tags, the gene gets added as a variable `gene` which you can access the same way as you access the variable `entity`.
* To open a page at a button click, use the `data-href` attribute to specify the href: `<button type="button" class="btn" data-href='<the link>'>Button label</button>`.
* These are just examples, many powerful constructs are possible.

### Genome browser

You can show the genome browser, zoomed in on this specific entity.

In the body, add a placeholder div for the genome browser:
    `<div id="modalGenomeBrowser"></div>`

At the bottom of the template, add script tags to instantiate the genome browser:

```javascript
<script>
    molgenis.dataexplorer.data.createGenomeBrowser({
        pageName: 'modalGenomeBrowser', 
        noPersist: true, 
        chr: ${entity.getString("Chr")}, 
        viewStart: ${entity.getString("Pos")} - 10000, 
        viewEnd: ${entity.getString("Pos")} + 10000
    });
    
    setTimeout(function(){
        $('.modal-body').animate({scrollTop:0},0);
    }, 10);
</script>
```
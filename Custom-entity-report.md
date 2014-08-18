You can enable the display of a generic entity report in the data explorer by setting the runtime property `plugin.dataexplorer.rowClickable` to `true`.

You can customize this report for specific entities by adding a Freemarker Template with the entity's name.

1. In the top menu, go to Entities, Freemarker Template.
2. Push the plus icon.
3. The Name is **view-specific-_&lt;the entity name&gt;_.ftl** so for an entity named `ASE`, specify `view-specific-ASE.ftl`
4. The Value is a Freemarker Template. The model will contain a variable named `entity` which you can use to customise the contents. 
These features are either implemented only in the non-react variants of evolutility, or they're only partly developed.
Either way, these are features that should also be implemented in our project.

> **NOTE: The following is copied from the Evolutility documentation. Actual project design may be slightly different.**

## Views for One model

### JSON
JSON representation of the data.

![JSON](https://raw.githubusercontent.com/evoluteur/evolutility-ui-jquery/master/doc/screenshots/one-json.gif)
```javascript
var vw = new Evol.ViewOne.JSON({
            el: myElement,
            uiModel: myUIModel,
            model: myModel
        });
```


## Views for Actions
Backbone Views for actions on a collection or a model.
### Filter
View used to build a structured query to filter a collection.

![Filter](https://raw.githubusercontent.com/evoluteur/evolutility-ui-jquery/master/doc/screenshots/action-filter.gif)
```javascript
var vw = new Evol.ViewAction.Filter({
            el: myElement,
            uiModel: myUIModel
        });
```

Code: [/js/view-action/action-filter.js](https://github.com/evoluteur/evolutility-ui-jquery/blob/master/js/view-action/action-filter.js)

### Export
View to define export options and preview the collection export in different data formats (CSV, TAB, HTML, XML, SQL and JSON).

![Export](https://raw.githubusercontent.com/evoluteur/evolutility-ui-jquery/master/doc/screenshots/action-export.gif)
```javascript
var vw = new Evol.ViewAction.Export({
            el: myElement,
            uiModel: myUIModel,
            collection: myCollection
        });
```

Code: [/js/view-action/action-export.js](https://github.com/evoluteur/evolutility-ui-jquery/blob/master/js/view-action/action-export.js)

### Import
View to import data from a CSV or JSON file. It is a work in progress.

```javascript
var vw = new Evol.ViewAction.Import({
            el: myElement,
            uiModel: myUIModel,
            collection: myCollection
        });
```

Code: [/js/view-action/action-import.js](https://github.com/evoluteur/evolutility-ui-jquery/blob/master/js/view-action/action-filter.js)

## Collaboration and user comments (exclusive to Evolutility ASP.NET variant)

Any application component can be set to allow users to post comments on any record.

This is done setting Evolutility web control property UserComments to one of the following values:

* None
* Read only
* Logged Users
* Anonymous

[More info on user comments](http://evolutility.org/doc/EvoDoc_Collaboration.aspx)

## EvoDico Wizards

EvoDico provides a set of 4 wizards to build applications more easily.

* [Build Apps](http://evolutility.org/doc/EvoDico_Wiz_Build.aspx) - to build new applications from scratch.
* [Install Apps](http://evolutility.org/doc/EvoDico_Wiz_Install.aspx) - to install packaged applications
* [Import XML](http://evolutility.org/doc/EvoDico_Wiz_XML2DB.aspx) - to import existing XML Evolutility metadata
* [Map DB](http://evolutility.org/doc/EvoDico_Wiz_DBScan.aspx) - to map existing database tables

# More Resources

* [Evolutility ASP.NET Documentation](http://evolutility.org/doc/evodoc.aspx)
* [Evolutility UI-React Documentation](https://github.com/evoluteur/evolutility-ui-react/blob/master/README.md)
* [Evolutility UI-JQuery Documentation](https://github.com/evoluteur/evolutility-ui-jquery/blob/master/README.md)
* [Evolutility Server-Node Documentation](https://github.com/evoluteur/evolutility-server-node/blob/master/README.md)
Welcome to the ITLec.Xrm.JS wiki!

# HOWs

* [How To Make TextBox AutoComplete Using All Entities Logical Name - Using Web API - Inside MS Dynamics 365 CRM? ](http://www.itlec.com/2017/09/textbox-autocomplete-entity-logicalname-dynamics365.html)

* [How To Create Web Resource Displays All Entities Logical NameLookup Using Web API Inside MS Dynamics 365 CRM?](http://www.itlec.com/2017/09/All-Entities-LogicalName-Lookup-WebResource-Dynamics365.html)

* [How To Convert String Field To OptionSet Inside MS Dynamics 365 CRM?](http://www.itlec.com/2017/12/Advanced-OptionSet-web-resource.html)

# Available Functions:-
* ### ITLecXrmUtils:-
* * GetXrm()
* * GetJSON()
* * GetWindowParent()
* * GetMscrm()
* * SetLookupObjectsWithCallback(callbackReference,
                lookupField,
                lookupStyle,   // "single" or "multi"
                lookupTypes,
                lookupBrowse,
                bindingColumns,
                additionalParams,
                showNew,        // "0" or "1"
                showProp,
                bPopulateLookup,
                defaultType
                searchString,
                dataProviderOverride,
                defaultViewId,
                customViews,
                filterRelationshipId,
                rId,
                rType,
                rDependAttr,
                allowFilterOff,
                disableQuickFind,
                disableViewPicker,
                viewsIds,
                additionalFetchFilter,
                additionalFetchFilterTypes
                )
* ### ITLecXrmUtilsLookup:-
* * ITLecXrmUtilsLookup.OpenLookupFilter('Account Advanced Find View', AlertItems);
        function AlertItems(lookupItems)
        {
            if (lookupItems != null) {
                if (lookupItems.items.length > 0) {
                    var lookupItemName = lookupItems.items[0].name;
                    var lookupItemId = lookupItems.items[0].id;
                    alert(lookupItemId);
                }
            }
        }

* ### ITLecXrmUtilsControl :-
* * GetControlValue()
* * SetControlValue()
* * GetAttributeControlType() //Retun standard, iframe, lookup, optionset, subgrid, webresource, notes, timercontrol, kbsearch, customcontrol: <namespace>.<name>, customcontrol: <namespace>.<name>, customsubgrid:<namespace>.<name>//Return will be string "boolean,datetime,decimal,double,integer,lookup,memo,money,optionset,string"


* ### ITLecHTTPUtilsRequest :-
* * GetODataObjectResult(url)
* * PostAsync(_Url, functionName)
* * GetAsync(_Url, functionName)

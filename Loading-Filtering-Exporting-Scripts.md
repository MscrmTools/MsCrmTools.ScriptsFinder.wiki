# Loading Scripts
To load libraries and events registered, use the button "Find Scripts usage". There is two options here:
* Load scripts for all entities : This will take a long time since it will load all entities, then all forms and all homepage grids for each entity
* Load scripts for entities in a solution : This will be faster since only forms and homepage grids for entities in the selected solution will be retrived

Once loaded , the following information are displayed:
* For Libraries:
    * **Type**: "Form Library" or "Homepage Grid Library"
    * **Entity**: The display name of the entity the library is registered for
    * **Entity Logical name** : The logical name of the entity the library is registered for
    * **Form name** : The form where the library is registered in (only for Form Library)
    * **Form Type** : The type of the form where the library is registered in (only for Form Library)
    * **Form State** : The state of the form where the library is registered in (only for Form Library)
    * **File** : The name of the Javascript webresource 
* For Events:
    * **Type**: "Form event", "Subgrid event" or "Homepage Grid event"
    * **Entity**: The display name of the entity the event is registered for
    * **Entity Logical name** : The logical name of the entity the event is registered for
    * **Form name** : The form where the event is registered in (only for Form event)
    * **Form Type** : The type of the form where the event is registered in (only for Form event)
    * **Form State** : The state of the form where the event is registered in (only for Form event)
    * **Event** : The type of event (onload, onsave, onchange, ontabstatechange, onrecordselect) 
    * **Control** : The display name of the control against which the event is registed (only for event onchange and ontabstatechange)
    * **Control Logical name** : The logical name of the control against which the event is registed (only for event onchange and ontabstatechange)
    * **File** : The name of the Javascript webresource used by the event
    * **Method** : The method of the webresource used by the event
    * **Pass Execution context** : Indicates if the event sends the execution context to the method as the first argument
    * **Parameters** : Custom parameters to pass to the method
    * **Enabled** : Indicates if the event is enabled or not

# Filtering scripts

To filter loaded libraries and events, click on the button "Show Filters". 

Fill the filter controls to filter result. 

Click on button "Clear Filter" to remove any filtering

# Export Scripts

Click on button "Export to csv" and specify the path where to save the file
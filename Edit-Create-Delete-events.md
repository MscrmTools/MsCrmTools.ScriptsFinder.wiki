# Edit events

Once loaded, events can be edited. Just select an event and a new panel is shown at the bottom of the tool.
This panel shows the current values and allows you to provide a new value for the event.
You can edit:
* The library used
    * You can load Javascript webresources for the connected environment by clicking on the refresh button next to the library dropdownlist (only unmanaged webresources that don't start with string "cc_" are loaded)
* The method used
* If the event needs to pass the execution context as the first argument of the method
* The custom parameters
* If the event is enabled or not

When the event is updated, click on button "Save" to store changed values locally. The item is dispayed in bold in the list and an "edit" icon is displayed.

You can discard local changes or apply local changes to the environment by using corresponding buttons in the toolbar.

# Create event

You can also create new events. To do so, just click on button "New".
A dialog appears and let you define the properties for the new event:
* **Entity** : only entities for the selected solution are displayed, when scripts have been loaded from a solution
* **UI item** : It can be any "Quick Create form" or "Main form" of the entity or the Homepage Grid of the entity
* **Control** : It can be one of the tabs, the subgrids or the attributes from the selected form, or "Homepage Grid" 
* **Event** : Available events depend on the control selected. If the control is a subgrid or the Homepage Grid, and the event is "onchange", an additional field is displayed to define the attribute that should trigger the onchange event
* **Library** : One of the webresource. You can reload webresources using the refresh button next to the dropdown list
* **Method** : Method from the webresource to be called when the event is triggered
* **Pass Execution Context** : Defines if the execution context must be passed as the first argument of the method called
* **Parameters** : Custom parameters
* **Enabled** : Defines if the event is enabled or not

When creating an event, if the library selected is not already included in the form or the homepage grid, a new library registration is added.

A new event or library is added in the list, in bold, and a "plus" icon is displayed

You can discard local additions or apply local additions to the environment by using corresponding buttons in the toolbar.

# Delete events

It's also possible to delete an event or a library. To do so, click on the button "Delete"
Items are marked to be deleted, in bold, with a "minus" icon. 

When marking a library to be deleted, events that use this library are also marked to be deleted

You can discard local deletions or apply local deletions to the environment by using corresponding buttons in the toolbar.

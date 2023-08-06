## Filters features/bugfixes

### Updating the current filter dinamically

Considering the ajax retrieval of deals is now significantly faster than in was in releases 22.3.x and older, it seems like a waste of time having to reload the page to see changes in a given filter reflected in the data. In this PR I'm trying to apply any changes to the active filter inmediately.

In the following animation, we see a filter called **sólo arriendo departamentos** whose conditions are changed to select only housed on sale. Its name is changed to  **sólo venta casas**. The filter is then updated and the following events take place:

 - The filter modifications are persisted without reloading.
 - The navigator fires a request with header `cache-control = no cache` retrieving the new definition of available filters
 - The "available filters" selector is recreated with the new definition, reflecting the new name inmediately
 - The navigator obtains a new version of the deals, matching the new criteria defined in the filter, and repopulates the datatable with them.

![venta_casas](https://github.com/lacasadejuana/edge-resizer/assets/238439/808327db-b032-4349-8e11-903b00dd1b4f)

The fact that the select control reflects the updated name proves the information was correctly refreshed. In previous scenarios, the selector would either show the outdated name, or wouldn't show the new filter at all.

The datatable will display -briefly- the content "no results". This happens because we need to clear the table and give it time to mutate the DOM before actually appending new data. Doing otherwise will cause inconsistent behavior.



____________


### Experimental: change current filter dynamically

This is the same functionality as above, applied to the use case of changing the active filter using the select control (previously this triggered a page reload)

![dynamic_filters png](https://github.com/lacasadejuana/edge-resizer/assets/238439/09844188-18e3-4cd2-8dd4-a96914d596b1)

This task has proven to be more challenging than the first one, given the fact that different filters will almost always use a different set of columns. Requesting the wrong columns from the backend will be reflected as incomplete columns in the datatable. Clicking the search button would fix the issue, but our mission is to take the workload off the users, not adding additional steps to their operational overhead.

The first use case (updating the filter) will always work, even if the user changes the column set. The glitches detected when changing the column set do only apply when it's done programmatically.

I'm considering leaving this functionality as opt-in using a switch in the user's profile.


__________________

### Additions to Negocio's creation screen

When completing RUT and email inputs, it submits a search request to check if there's already a person with those traits. This behavior is complimentary to the name autocompleter that's already implemented.

![autocompleter_negocios](https://github.com/lacasadejuana/edge-resizer/assets/238439/09a9010b-c716-4082-b185-eb57e437fb00)

I also added an address autocompleter to negocios's creation screen. Completing the address with also update the comuna and two hidden inputs containing the coordinates. (these inputs were made visible only for this video)

@rodrigo: in case this PR is merged, I'll leave it to you the part of dealing with the coordinates properly in the backend. I'd rather not tamper with a method you know better than I do.

__________


### Autocompleter for addresses on negocios's datatable

Specifically for the address field, I added a new component type. It's a static text container displaying the address **until clicked**  at which point it becomes a google autocompleter. It reacts to the "place changed" event completing the coordinates and comuna for the corresponding negocio and saving them all. This happens even if these fields aren't present in the table.

 
The input also has a button that opens the place in google maps. The link is computed using the coordinates if present (exact place), falling back to an alternate link using the address otherwise (approximate place). 

![autocompleter_dtt](https://github.com/lacasadejuana/edge-resizer/assets/238439/2bf1ccc0-07f0-4f28-bb17-a32628a3f4fc)


 ## Autocompleter for "vende con nosotros"

For this I had to change Select2 controls and replace them with TomSelect. They will react to an address autocompletion synchronizing the region and municipality when needed

![geolocation_regiones](https://github.com/lacasadejuana/edge-resizer/assets/238439/2910d0fc-60f8-4076-ab01-56ed7846f671)

The lat and lng inputs were made visible for this demo only.

@rcardenas again, I need your help to see the coordinates information is correctly persisted, for I don't want to modify your method.




_______

## Map features/bugfixes

### Restores the map customizable markers

The bug reported by Javiera, regarding the map becoming unresponsive, happened because of the dynamic marker rendering. This feature allowed for real time customization of color, size, icon and transparency of each layer's markers.

However, because of the logic used by google maps's datalayer renderer, the above meant recomputing an icon for each marker present in the map after every zoom, pan, mouseover, mouseout or click event, meaning hight CPU consumption and eventually losing the event listeners declared on each feature (point, linestring or polygon).

The version that's currently in production resolved this problem by declaring a static marker for each layer, but I refined this solution by restoring the ability of customizing each layer's marker, with the difference that the marker is statically set after each modification to it, so there's no recomputing involved when you interact with the map. The customized marker will be persisted in the layer's settings once you save the map.

![custom_marker](https://github.com/lacasadejuana/edge-resizer/assets/238439/11593000-11a5-43e8-bcc9-f00c7753665f)

### Generic geojson layers

Also, the map view now has support for **generic geojson layers,** of which I added the schools and metro station layers. Previously, the geojson layer was tailored to work with barrios only, so it needed to be refactored parametrizing options previously hard coded.

![metro_layer](https://github.com/lacasadejuana/edge-resizer/assets/238439/c8621213-bbf8-4aca-9214-59da50f53361)

The icons for generic geojson layers are not customizable for the time being. They'll need to be defined in the geojson file or fallback to a default settings object.






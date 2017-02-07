# Road & Lane Closure Map and Table Listing Process

The [Road & Lane Closure code](https://github.com/Commbocc/sitecore_designs/blob/gh-pages/maps/demos/road-lane.html) is read by the [`hc-map` asset](https://github.com/Commbocc/sitecore_designs/blob/gh-pages/js/hc-map.coffee) and runs the following workflow to generate the final rendering of the map and table listing, of which a demo can be seen [here](http://commbocc.github.io/sitecore_designs/maps/demos/road-lane):

1. An instance of the [HcMap class](https://github.com/Commbocc/sitecore_designs/blob/gh-pages/js/hc-map.coffee#L4) is generated with `<figure class="hc-map-v2">`
2. Each element within `.hc-map-v2` [generates](https://github.com/Commbocc/sitecore_designs/blob/gh-pages/js/hc-map.coffee#L27) a MapObject 

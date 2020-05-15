****Objective:**** Add an interactive map to your app. Add the "hb_alcohol_admissions.csv" dataset and the "HB_boundary.rds" shapefile to the app. Plot the rates by health board in a map and allow users to select what time period they want to visualise.

### Data
The dataset "hb_alcohol_admissions.csv" comes from the ScotPHO's profile tool. It includes number and standardizes rates of hospital admissions by NHS Health Board for two periods of time. It contains the area name and also the standard geography codes for each one of them.

The shapefile "HB_boundary.rds" contains the boundaries for the Scottish Health Boards. It includes a series of polygons identified by the standard geography codes.

### Detailed instructions
* Create a folder for your app. Inside this folder create a folder called "data" and copy there the files "hb_alcohol_admissions.csv" and "HB_boundary.rds" found in the [data folder](https://github.com/ScotPHO/r-pubhealth-workshop/tree/master/data).
* Open the empty_shiny_app.R script and save it with a different name inside your app folder.
* Load the packages you need to read, manipulate and visualise the data plus shiny in the global part of the script. Use the ones you used in the previous exercise as a start. You will need the package "leaflet" for the map.
* Read in the dataset and shapefile in the global part of the script.
* Add a dropdown filter for year in the UI side. You can do that using selectInput:
`selectInput("year", label = "Select a period", choices= c(list of periods here))`
* Create a renderLeaflet function in the server side.
* Add code filtering your data based on the input: `alc_adm_filt <- alc_adm %>% filter(period == input$period)`
* Merge your data with the boundary. This will be the object you will plot in your map. You will need to use the "merge" function of the sp package (which loads when you load Leaflet): `map_data <- sp::merge(hb_bound, alc_adm_filt, by= "code")`
* Add the code that creates the map to the renderLeaflet function. Leaflet has a great website to explain how use it in R. [This example](http://rstudio.github.io/leaflet/choropleths.html) should help.
* This could be your first step:
`    leaflet() %>%
      addPolygons(data=map_data)`
* Then you might want to add some colour to the map. There are many ways of customise your palettes. This method, divides your areas in four groups and assign a colour in an yellow to red gradient: ` pal <- colorQuantile("YlOrRd", domain = map_data$rate, n = 4)`
* With the palette created add this to addPolygons function: `fillColor = ~pal(rate), opacity = 1.0, fillOpacity = 0.5`
* To add a background map add this function to the Leaflet pipe: `addProviderTiles(providers$CartoDB.Positron)`
* If you want to add a label that appears when you hover over an ares you can include something like this in the addPolygon function:     `label = (sprintf( "<strong>%s</strong><br/>Total: %g<br/>Rate: %g",`
`map_data$area_name, map_data$numerator, map_data$rate) %>% lapply(htmltools::HTML))`
* If you get stuck with the code to create the map take a look to the "solved" example in the exercises folder.
* Also, on th UI side you need to include an output function to show the chart:
`leafletOutput("bar_plot")`
* You can adjust the height of the map: `leafletOutput("map", height="550px")`

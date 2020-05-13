****Objective:**** Add charts to a Shiny app and make them interactive. Add the "st_rates_by_ethnicity_age_dep_2011.csv" and "RII_SII_by_ethnicity_age_dep_2011.csv" datasets to the app. Plot the rates by deprivation group for the overall age group and outcome poor general health, letting the user select the ethnicity. Let the user select RII or SII and then plot these measures by ethnicity. If you have time add the error bars.

### Detailed instructions
* Create a folder for your app. Inside this folder create a folder called "data" and copy there the files "st_rates_by_ethnicity_age_dep_2011.csv" and "RII_SII_by_ethnicity_age_dep_2011.csv"found in the [data folder](https://github.com/ScotPHO/r-pubhealth-workshop/tree/master/data).
* Open the empty_shiny_app.R script and save it with a different name inside your app folder.
* Load the packages you need to read, manipulate and visualise the data plus shiny in the global part of the script. Use the ones you used in the previous exercise as a start.
* Read in the datasets used for the visualisation in the global part of the script. Again you can reuse the code you used in the previous exercise.
* You should be able to add now some user control on what is shown in the chart.
* First, let's add a dropdown filter for ethnicity in the UI side. You can do that using selectInput:
`selectInput("ethnicity", label = "Select an ethnicity", choices= c(list ethnicities here))`
* Instead of having to list all your ethnicities one by one, you can create an object that list them and stores automatically. Try this approach:
`ethnicity_list <- unique(dataset$ethnicity)`
`selectInput("ethnicity", label = "Select an ethnicity", choices= ethinicity_list)`
* You can run the app and use the dropdown filter, if you select a different ethnicity it won't change anything as the selection is not linked to anything.
* Add the code that creates the chart to a renderPlot function in the server side. Your code should look something like this:
`output$bar_plot<- renderPlot({include here the code that creates the chart})`
* If you get stuck with the code to create the chart take a look to the "solved" example in the exercises folder.
* Also, on th UI side you need to include an output function to show the chart:
`plotOutput("bar_plot")`
* To link the user input to the chart we need to make the chart reactive. Inside your renderPlot, before the code of the chart, filter the data based on the user selection:
`data_plot <- data_plot %>% filter(ethnicity == input$ethnicity)`
* Run the app and now when you select different options in the dropdown the chart will change.
* For the RII and SII chart follow a similar approach but with the other dataset.


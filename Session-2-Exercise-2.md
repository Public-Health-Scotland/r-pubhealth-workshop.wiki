****Objective:**** Add the static chart created in Exercise xxx to a Shiny app and make it interactive. First you will add the static plot and after that you will make change depending on some user input.

* Open the empty_shiny_app.R script
* Load the packages you need to read, manipulate and visualise the data plus shiny in the global part of the script. Use the ones you used in Exercise xxx.
* Read in the datasets used for the visualisation in the global part of the script. Again you can reuse the code you used in Exercise xxx.
* Add the code that creates the static plot to a renderPlot function in the server side. Your code should look something like this:
`output$static_plot <- renderPlot({include here the code that creates the chart})`
* Now you can show this plot on the UI side using plotOutput("name of output"):
`plotOutput("static_plot")`
* If you run the app now, you should be able to see your static chart in the app.
### Interactivity
* You should be able to add now some user control on what is shown in the chart.
* First, let's add a dropdown filter for ethnicity in the UI side. You can do that using selectInput:
`selectInput("ethnicity", label = "Select an ethnicity", choices= c(list ethnicities here))`
* Instead of having to list all your ethnicities one by one, you can create an object that list them and stores automatically. Try this approach:
`ethnicity_list <- unique(dataset$ethnicity)`
`selectInput("ethnicity", label = "Select an ethnicity", choices= ethinicity_list)`
* You can run the app and use the dropdown filter, if you select a different ethnicity it won't change the chart as it is still not linked to the chart.
* To link the user input to the chart we need to make the chart reactive. Inside your renderPlot, before the code of the chart, filter the data based on the user selection:
`data_plot <- data_plot %>% filter(ethnicity == input$ethnicity)`
* Run the app and now when you select different options in the dropdown the chart will change.


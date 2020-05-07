****Objective:**** Create a simple Shiny application.

* Open the empty_shiny_app.R script and save it with a different name.
* Load the packages ggplot, dplyr and shiny in the global section.
* The empty script already contains the structure a Shiny app has: ui (user interface), server (where calculations and charts go), global (packages, functions, datasets). At the end of the script you will see the command to run the app:
`shinyApp(ui = ui, server = server)`
* You can click the Run App button in the top right corner of the script to view the app.
* Now you can start editing and adding content to your stuff.
* Let's start adding a title:
`h2("R for Public health and health inequalities")`
* Run the app again.
* In the global side you can load the data:
``
* The data is now loaded in the app. To do something with it, you can include some operations in the server side.
* Create an object to contain xx characteristic of a variable:
``
* Filter the data based on that object:
``
* And now tell Shiny what you want to do with the data. For example add a table with first few columns:
`output$table <- renderTable({ head(data) })`
* And create a title for the table:
`output$table_title<- renderText({ paste0(characterrrrr) })`
* Now this codes run when you press Run app, but it's not showing anywhere, becauce it needs instruction to where to put it in the user interface. Go to the user interface and add:
h2(textOutput("table_title")), tableOutput("table")
* Run app and hopefully this should show what you wanted!

****Objective:**** Create a simple Shiny application. Add the "st_rates_by_ethnicity_age_dep_2011.csv" to the app and create a table and a title showing a subset of this dataset based on ethnicity.

### Introduction to the dataset
st_rates_by_ethnicity_age_dep_2011 is a dataset based on Census data. It includes standardizes rates on self-rated health for different ethnicities split by age group and SIMD deprivation quintile. The standardizes rates refer to two measures of self-rated health: poor general health and limiting long-term illness.

### Detailed instructions
* Create a folder for your app. Inside this folder create a folder called "data" and copy there the file "st_rates_by_ethnicity_age_dep_2011.csv" found in the [data folder](https://github.com/ScotPHO/r-pubhealth-workshop/tree/master/data).
* Open the empty_shiny_app.R script and save it with a different name inside your app folder.
* Load the packages dplyr, readr and shiny in the global section.
* The empty script already contains the structure a Shiny app has: ui (user interface), server (where calculations and charts go), global (packages, functions, datasets). At the end of the script you will see the command to run the app:
`shinyApp(ui = ui, server = server)`
* You can click the Run App button in the top right corner of the script to view the app.
* Now you can start editing and adding content to your stuff.
* Let's start adding a title:
`h2("R for Public health and health inequalities")`
* Run the app again.
* In the global side you can load the data:
`st_rates_ethnicity <- read_csv("data/st_rates_by_ethnicity_age_dep_2011.csv")`
* The data is now loaded in the app. To do something with it, you can include some operations in the server side.
* In the server side create an object to contain one value for a variable, for example for ethnicity:
`ethnicity_chosen <- "Mixed" `
* Filter the data based on that object:
`ethinicity_filtered <- st_rates_ethnicity %>% filter(ethnicity == ethnicity_chosen) `
* And now tell Shiny what you want to do with the data. For example add a table with first few columns:
`output$table <- renderTable({ head(ethinicity_filtered ) })`
* And create a title for the table:
`output$table_title<- renderText({ paste0("Data for the ethnicity ", ethnicity_chosen) })`
* Now this codes run when you press Run app, but it's not showing anywhere, becauce it needs instruction to where to put it in the user interface. Go to the user interface and add:
`h2(textOutput("table_title")), tableOutput("table")`
* Run app and hopefully this should show what you wanted.
* If you get stuck a script with a this exercise "solved" can be found in the exercises folder.

# Fire Tool Menu <img src="www/FireToolMenu_logo1_readme.png" align="right" alt="Fire tool menu logo" width="150" />

This GitHub repository contains necessary code and materials for the [Fire Tool Menu](URL/TO/APP) app. The app is a product of the [manuscript](URL/TO/MANUSCRIPT) titled:
### *"    A compass and FireToolMenu for public lands managers to select and coordinate post-fire recovery tools suited to institutional constraints."*


> [!NOTE]
> * Funding was provided by the Northwest Climate Adaptation Science Center (NW CASC) (grant and cooperative agreement number UWSC14074), administered by the US Geological Surve and by the USDA NIFA McIntire Stennis project (1019284)
> * The conclusions and views presented in this work are those of the authors and should not be interpreted as representative of the views or policies of USGS, nor should any commercial products mentioned in the text be misinterpreted as being endorsed by USGS, USDA, or NWCASC.
> * For more details about the project, please refer the manuscript in [DOI URL HERE](PATH/TO/DOI)

<!-- App details and instructions -->
## Running the shiny app
* Please ensure that R is installed in the machine along with all the required packages that are listed in the `app.R` script under `# LOAD PACKAGES`
* Use the `Run App` function in RStudio to run the app locally. If the IDE of choice is VSCode, please ensure all VScode extensions required to run R and RShiny apps are installed.
* The all the code used to host and generate the FireToolMenu app is in the `app.R` script.
    + The user interface (UI) portion of the app is described and generated in the `ui` element in the `app.R` script
    ```R
        ###--------------------------------------------------------###
        ## UI
        ###--------------------------------------------------------###
        # Shiny App code
        ui <- shinydashboard::dashboardPage(...)
    ```
    + The underlying logic of the app is described and generated in the `server` element in the `app.R` script
    ```R
    ###--------------------------------------------------------###
        ## SERVER
        ###--------------------------------------------------------###
        # server <- shinyServer(function(input, output, session) { 
        server <- function(input, output, session) {...}
    ```
* The core organization of the data and classification of the tools (from which the logic of the app is generated) is from the `DST_table_v7.csv` file.

<hr>
<!-- Institution logos -->
<div align="center">
  <a href="https://labs.wsu.edu/meddenslab/" target="_blank"><img src="www/WSU.jpg" alt="WSU Meddens Lab" height="100" /></a>
  <a href="https://nwcasc.uw.edu/science/project/a-multi-scale-decision-support-platform-for-adaptive-management-of-post-fire-landscapes-in-the-inland-northwest/" target="_blank"><img src="www/NWCASC.png" alt="Northwest Climate Adaptation Science Center" height="100" /></a>
  <a href="https://www.firescience.gov" target="_blank"><img src="www/JFSP.png" alt="Joint Fire Science Program" height="100" /></a>
</div>

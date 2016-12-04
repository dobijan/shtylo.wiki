## How to install Shtylo?

### Acquire source code from Github

As R, the source language of Shtylo is an interpreted script language, one simply needs to get hold of the source code, no compilation or building is required. The source can be obtained through two methods: either using Git, or in a ZIP archive from the project's Github repository page. If you choose Git, I assume you're familiar with the process. You can user your preferred tool for the job: the Git shell or any graphical option like SourceTree or GitKraken.

If you are unfamiliar with Git, then you can always download the source in a compressed ZIP archive from [here](https://github.com/dobijan/shtylo). Simply choose a branch from the left dropdown and then click the green button and choose `Download ZIP`. For a guide on which branch to choose please consult [this](https://github.com/dobijan/shtylo/wiki/Flavours-of-Shtylo) wiki page.

### Installing R

To run Shtylo on any machine, one needs to install R first. On a machine running a GNU/Linux distribution this is quite easy, as most distributions have R available through the package manager. You can read [this](http://www.jason-french.com/blog/2013/03/11/installing-r-in-linux/) cool blog post if you get stuck.

On a Windows machine you can download the latest installer from [here](https://cran.r-project.org/bin/windows/base/). If you get stuck please consult [this](https://cran.r-project.org/bin/windows/base/rw-FAQ.html) FAQ page.

Please note, that running Shtylo is recommended on a GNU/Linux machine, as Shiny Server, the recommended medium of deployment supports only GNU/Linux. On a Windows machine one can circumvent this shortcoming by running the Shiny app from RStudio.

### (Optional) Installing RStudio

You don't _need_ RStudio to run Shtylo, but it is highly recommended, if you want to work with the source code, or if you simply want to use it on your local machine, not over a network. Also, it can be used as a host for the Shiny application instead of Shiny Server, which is covered later. RStudio is open source software and can be downloaded from [here](https://www.rstudio.com/products/rstudio/).

If you plan to deploy Shtylo on Windows, you cannot skip this step.

### (Optional) Installing Shiny Server

Installing Shiny Server is highly recommended, if you plan to deploy Shtylo for use over a network. If not, then all you need is RStudio. You can download Shiny Server from [here](https://www.rstudio.com/products/shiny/download-server/). Please read the [Administrator's Guide](http://docs.rstudio.com/shiny-server/) to learn about configuring Shiny Server and hosting Shiny applications.

If you don't want to read the Administrator's Guide, then here's a quick rundown:
- Assuming default configuration, your Shiny apps have to be hosted in the `/srv/shiny-server/<app folder>` directory.
- Let's assume you want to host Shtylo, then you should put the application code (the contents of the `src` directory) directly into `/srv/shiny-server/shtylo`, for example. This means `ui.R` and `server.R` are direct children of this folder.
- Now, assuming Shiny Server is running (depending on your distribution use systemd, upstart or init.d to start it), we can access Shtylo from the browser using the default port (3838): `localhost:3838/shtylo/`, if accessed from the machine running Shiny Server.

### Installing MongoDB

MongoDB is Shtylo's database technology of choice. It is required for the application to work, as all corpora are loaded from a Mongo instance. For an installation guide for MongoDB please head over to the official [website](https://docs.mongodb.com/manual/installation/). Please note that Shtylo has been tested only on version 3.0.x, but the features used are not expansive, it should work with literally _any_ version of MongoDB.

### Installing the project's dependencies from CRAN

The project has some package dependencies, which have to be installed before the application can start. As the project doesn't use package management yet (`packrat` is planned in the future) you have to install them one by one, from an R console, either from the shell, or from inside RStudio.

There are four packages that have to be installed:
* `stylo`
* `mongolite`
* `shiny`
* `shinyBS`
* `properties`

Please consult [this](https://www.r-bloggers.com/installing-r-packages/) blog post about how to install an R package.

### (Optional) Configuring Shtylo

Shtylo can be configured through the `.shiny_app.conf` properties file found in the `src` folder. If the default values are unsatisfactory, then you only need to modify them here: options like the database connection string, or the workspace directory can be set. Please follow the format already present in the default version of the properties file. When updating the repository contents from Github, you may want to make a backup of your own properties. You can test whether your properties have been loaded successfully by reading the console output of the app during startup.

### Starting Shtylo

If everything went well, then you are ready to start Shtylo. Start the MongoDB instance before starting Shtylo. If you chose to run the Mongo daemon on a different port than the default (27017), then you need to modify the connection string in `.shiny_app.conf`.

The easiest way to test Shtylo is to run it from RStudio. Please open the project in RStudio and have the `global.R`, `server.R`, or `ui.R` files open. RStudio will recognize it as a Shiny application and will enable to run it as such, opening a browser window. If an error occurs then the RStudio console will be helpful in determining the cause.

If you prefer to test the app from the command line, then use the `runApp` command as described [here](http://shiny.rstudio.com/articles/running.html).
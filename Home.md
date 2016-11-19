### Welcome to the Shtylo wiki!

This is the homepage of the project's wiki. If you'd like to know more about Shtylo, then please read further.

### What is Shtylo?

Shtylo is a web application written in [R](https://www.r-project.org/about.html) and more specifically, RStudio's [Shiny](http://shiny.rstudio.com/). It's purpose is to provide a friendly and efficient interface for the usage of [stylo](https://cran.r-project.org/web/packages/stylo/index.html), R's stylometry package. Stylo can also be found here on [Github](https://github.com/computationalstylistics/stylo). Shtylo enables users to use stylo as a web application, hosted on a central machine and sitting atop a central corpus database and accessible to many users from several machines.

### What is stylo?

The R package `stylo` was written by Maciej Eder, Jan Rybicki and Mike Kestemont, it's maintainer being the former. Click [here](https://sites.google.com/site/computationalstylistics/) if you'd like to know more about the authors.

The package's aim is to provide tools for the stylometric analysis of texts, that is, to enable the computational analysis of the _style_ of a corpus of somehow related texts. This chiefly is used for authorship attribution studies of natural language corpora, but could be used for anything else that is well pronounced by methods in the package. Please refer to the stylo documentation for elaboration. Such analysis was achievable before `stylo` as well, but this fantastic package greatly simplified the process: it incorporated all relevant statistical techniques in one software, as well as wrapping them in very handy helper functions to guide its user through the whole process of creating an analysis from a bunch of text files and plotting the results on various, very informative diagrams. The package even includes a graphical user interface, which is quite usable, at least by academia standards.

### The motivation behind Shtylo

However, on its own the package has some drawbacks. They stem from the fact, that this is an R package, it must be relatively self contained. The first drawback is the GUI and the user experience overall. It makes sense to run stylo on a high yield server machine and view the analysis result on any computer, from a browser. A researcher would not be forced to install the R Project on any computer she would like to run analyses on.

The second drawback is that stylo, or rather its high-level wrapper functions, use the file system to read texts from, and analysis results are also written to the local file system. This is somewhat problematic, doesn't scale well and for each analysis some manual directory sculpting is required. Stylo would be well served by a data source in the form of a database, where the analyses of, say, a team of researchers can be persisted in one place, but this requires software which manages the database and invokes stylo with the appropriate input while also managing the output.

Shtylo aims to be that software. It is a web application frontend for stylo, providing access to its functionality through a browser, while also introducing a data layer in the form of a MongoDB database. Although R is not really suited for the creation of web applications, Shiny does a good job on that front, and it is by far the easiest to invoke stylo from an R application.

Not all functionalities of stylo are yet available from the web GUI. Of the five main functions of the package only `stylo` is implemented yet:
* `stylo` - **DONE**
* `classify` - __MISSING__
* `oppose` - __MISSING__
* `rolling.delta` - __MISSING__
* `rolling.classify` - __MISSING__

If you're interested, then please read the [installation instructions](https://github.com/dobijan/shtylo/wiki/Installation-instructions).
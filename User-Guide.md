This page describes the usage of Shtylo. Both [flavours](https://github.com/dobijan/shtylo/wiki/Flavours-of-Shtylo) are covered. The page will be updated as new features, or flavours are added to the project.

## On corpora

Before we can run analyses, we need texts to run the analyses on. In this section I will cover uploading texts through Shtylo and choosing a collection (corpus) for use.

Let's talk a bit about how Shtylo organizes texts. Shtylo runs atop MongoDB, which means that the texts are loaded into collections, and collections always belong to databases. The important part is that, when texts are uploaded, they are always uploaded into a collection. When Shtylo invokes stylo, texts from the current connected collection are passed over for parsing, which means that one collection of texts means one batch of texts which will be analysed together. That is, for all intents and purposes in the context of Shtylo, a MongoDB collection is equal to a corpus. Corpora can be organized by database (well, they have to be), but the organizational idea behind it is not used by the software in any way. This means that you can use one database for all your corpora, or you can organize them by creator, by experiment, or by any other method, as you have complete freedom on that part.

### Full access version

Now let's see how to connect to a database / collection pair. Please note, that if the given pair does not exist, it will be created by Shtylo upon first uploading texts into the collection. Go to the Database view:

![Select database](images/select-database-view.PNG)

There you can see a connection dialog, which enables you to specify the connection parameters:

![Connection Dialog](images/connection-dialog.PNG)

Click on the connect button, and a similar sight should appear:

![Connection Successful](images/connection-successful.PNG)

Suppose this is a new collection, we should upload files into it now. Clic on the "Browse" button and select some text files, which will comprise a corpus.

![Select Files](images/selec-files.PNG)

After the files have been chose, the Upload button can be used to transfer them into the database.

### Read-only access

In this version, only connecting to a collection is supported.

The connection parameters are specified through the URL query string, and possibly not even handled by the end user. A user can be redirected to this page from somewhere else, where the desired collection can be specified, for example.

The URL string looks like this: `<host>:<port>?database=<database name>&collection=<collection name>`, for example `127.0.0.1:5735?database=shakespeare&collection=demo`.

## On analysis

Currently only the features provided by the ˙stylo˙ function are supported through the GUI. They can be accessed through the Stylometry view:

![Stylometry view](images/select-stylometry-view.PNG)

On the Stylometry view there a 3 main components:

* the Stylometry Log, providing information about events happening related to analysis,
* the Parameter Sidebar, which enables configuration of `stylo`,
* and the Results Pane, which holds the results of the analysis: plots, tables, and lists of words.

### Parameter Sidebar

The parameter sidebar will not be covered in depth, as these parameters are taken directly from the [guide](https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxjb21wdXRhdGlvbmFsc3R5bGlzdGljc3xneDpmM2U3OGUzZTM2YjkyYzM) for stylo, which I encourage you to read.

Some description is in order, however. I categorized the parameters into 7 tabs:
* **Input & Language**: concerned with input format of texts and their language
* **Features**: choose between word or character n-grams, n-gram size, case preservation
* **Most Frequent Words**: how many MFW's to use during analysis, should there be more runs for a BCT?
* **Culling**: how many MFW's to cull during analysis, should there be more runs for a BCT?
* **Statistics**: select the statistical method to use, as well as configure it
* **Sampling**: select sampling method and configure it
* **Output**: configure the output plot parameters

This more or less follows the layout of parameters on the original stylo GUI, but there are exceptions.

Having configured stylo, please click the "Run Stylo" button:

![Run Stylo](images/parameter-sidebar.PNG)

Progress is signalled by a Shiny progress bar, which can be seen in the bottom right corner of the browser window. Shtylo tries to give meaningful feedback on the progress of the job, but this is limited by the synchronous nature of stylo.

![Stylo progress](images/stylo-progress.PNG)

### Results Pane

The Results Pane holds the result of the stylo invocation. You can access the 

* plot, 
* feature frequencies by text, 
* text distances, 
* all features 
* and used features.

All data are available for download by clicking the "Download" link on the respective zab of the Results Pane. The plot is available in all formats supported by stylo. Tabular data is converted by Shtylo into CSV format for further analysis by the interested. CSV files are remarkably easy to handle in R.

![Results Pane](images/results-pane.PNG)
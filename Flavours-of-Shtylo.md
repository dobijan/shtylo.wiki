## What's up with these flavours?

Shtylo comes in 2 flavours. It means that there are 2 simultaneous versions of the software. The need arises from the fact, that Shtylo, as a server applicaton for stylo, will be accessed by many users and the exact setup can differ for a given deployment. As R is not really suited for such complex distributed systems (Shiny was devised for researchers to present their findings in a friendly web based reactive environment...) dependency injection, configuration management, wiring of components based on configuration is difficult (if not impossible) to pull off. I am unsure of the best way to achieve that. And so, two versions came to be, both of which are explained below.

### Full access version

This version can be found on the `db-config` branch of the repository. This version includes a Database view, which users can access to create and/or connect to a database and a collection. Furthermore, having connected to a collection, users can upload texts into that collection, creating corpora for a given experiment. The full-access version is useful, if you'd like to manage the database contents through Shtylo, using it both for corpus creation and analysis.

### Read-only access version

This version can be found on the `url-config` branch of the repository. This version lacks the Database view, however, the database and collection can be specified through URL query parameters. The read-only access version is useful, if you want to use Shtylo only for analysis purposes, and corpus creation, data management is solved through other means, possibly to enable more fine grained authentication / authorization requirements.
# Introduction
Currently the website uses a database with some dummy data. In essence it is just a simple .sqlite3 file that is stored on Github pages. The client loads the file in its browser and can then make queries.

We use [sql-js](https://sql.js.org/#/) to manage the database in the browser.

Note:
The final website will not use this database and it will instead be completely replaced by the new dataspace. Some of the queries made to this database could depend on how sqlite functions and might be different for the dataspace. At time of writing documentation of this dataspace is not available.
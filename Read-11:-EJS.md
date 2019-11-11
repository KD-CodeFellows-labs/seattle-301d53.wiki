**Read**
* [Watch EJS tutorial from WalkThroughCode on YouTube, Videos 1-5](https://www.youtube.com/playlist?list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt)
  * Note that this series of videos should take approximately 20 minutes to watch

EJS is a templating tool like handlebars that lets you create html with minimal javascript.  In your templates to can create loops and if else statements.

**Skim**
* Skim: [EJS Tutorial](https://scotch.io/tutorials/use-ejs-to-template-your-node-application)
* Skim: [Source Code for the EJS Tutorial](https://github.com/scotch-io/node-ejs)
  * Review the code that goes along with the tutorial
**Reference**
* Reference: [Google Books API Docs](https://developers.google.com/books/docs/v1/using#WorkingVolumes)
  * Specifically the section about working with Volumes. Review the sample request and response. Practice making requests using Postman and consider the possible properties of the response that you may want to include in your book application.
  
> Here is an example of searching for Daniel Keyes' "Flowers for Algernon":

`GET https://www.googleapis.com/books/v1/volumes?q=flowers+inauthor:keyes&key=yourAPIKey`

The only required parameter here is `q`.

* Reference: [EJS Docs](http://ejs.co/)
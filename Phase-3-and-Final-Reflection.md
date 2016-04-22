##Starting out

Most of the team felt a little lost at the end of phase 2, so we made the decision to restart from scratch for phase 3. The hope was that in rewriting the project, we would be able to better understand how everything fit together. The project was mapped out, with the intention that the front-end and back-end would be developed independently based on the API design, and later combined.

##Successes

We managed to rebuild the site, both front and back, producing a functional site off of a local docker machine. The front-end re-implemented tables, sorting, paging, and embedded maps; created services to handle the REST calls; and developed an implementation for searching the site. The back-end re-implemented classes for scraping data; properly linked the database to the API; and fixed routing to deliver front-end resources. The back-end team also managed deployment, producing scripts to allow the team to quickly deploy the project on local docker-machines for trial purposes. Those scripts were also used for production deployment.

##Challenges

With a complete rewrite, there were many problems that arose: previous assumptions about how the data would be structured had to be reviewed; during development, unforeseen complications created problems with routing and parsing data; and during deployment, we were running into issues with Namecheap and Carina.

##Where to improve

Routing should be expanded, to allow users to go directly to a page, rather than forcing the user to go through the homepage and navigating through the site.

The underlying data should be better managed; there are some edge cases, such as when the Trulia response doesn't contain all the expected data: this happens more with smaller cities and neighborhoods, where there may be no listings within the data returned.

Navigation should be improved; this problem is related to the data problem, since several the front-end relies on certain data to be present to dynamically produce links (urls and link-text).

We ought to have developed more tests, and earlier. We unfortunately did not devote enough time or resources to developing good tests, and our project suffered as a result.

A friendlier API would be an improvement, since the current design forces the user to make at least two calls: one to find the key, and another using the key to get specific model information.

##Key take-aways

Start with a simpler design; throughout the project, we found that we were forced to cut many ideas, and as a result, we had a lot of wasted effort. A more tightly-defined scope would have helped us progress through the project more easily, and would have reduced the number of complications encountered.

Find quality data to build off of; by quality, we wanted stable, consistent data. While Trulia is stable as a website, we found that their API changed midway through the project. This isn't entirely their fault, either, since they themselves source their data, and their data provider changed.

Some things can't be accounted for; as explained above, our data provider changed their output, which forced us to adapt on the fly.
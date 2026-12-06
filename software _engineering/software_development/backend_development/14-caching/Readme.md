# Caching

Caching is a technique of storing frequently used data or information in a local memory, for a certain time period. So, next time, when the client requests the same information, instead of retrieving the information from the database, it will give the information from the local memory. The main advantage of caching is that it improves the performance by reducing the processing burden.

**Server side** - Server-side caching temporarily stores web files and data on the origin server to reuse later.
When the user first requests for the webpage, the website goes under the normal process of retrieving data from the server and generates or constructs the webpage of the website. After the request has happened and the response has been sent back, the server copies the webpage and stores it as a cache.

Next time the user revisits the website, it loads the already saved or cached copy of the webpage, thus making it faster.

- [Server-side caching ](https://www.starwindsoftware.com/resource-library/server-side-caching/)
- [Server-side caching and Client-side caching](https://www.codingninjas.com/codestudio/library/server-side-caching-and-client-side-caching)

**Reasons for caching** -

1. Reduce latency - Faster access to data compared to fetching a database or external service.
2. Decrease load - Reduces the number of calls to the backend systems or databse.
3. Improve scalability - Helps application handle higher traffic loads effeciently.

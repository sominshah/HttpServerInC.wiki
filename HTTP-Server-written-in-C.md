# What is the HTTP Server?
The Hypertext Transfer Protocol (HTTP) is an application-level protocol for distributed, collaborative, hypermedia information systems. 
HTTP has been in use by the World-Wide Web global information initiative since 1990.
The main function of an HTTP server is to receive and process the requests of HTTP client-agent and sends responses accordingly.
# Why did I implemented it in C Language?
C is a general-purpose programming language and can efficiently work on enterprise applications, games, graphics, AI, and applications requiring calculations, etc. 
The faster execution speed of C makes it useful for the applications that largely depends on the time.
In today's world of e-commerce and AI, time to market is everything. CMS' like Wordpress and others offer almost ready to deploy web pages.
C development is not particularly easy when compared to technologies like PHP, Java, C#. Web developers tend to select simpler languages with features like garbage collection and less source code, that prioritize quick results over performance.
very few good C libraries are available for web servers.
# Technologies used in this project
### Language: C [created Custom parser,Custom Data Structure library, WinSock for socket programming, and win32 for multi-threading both are available in MinGW]
# How does it work?
It is based on the HTTP 1.1 protocol to provide HTTP services to the client.
* For every new client it creates a new TCP connection and after the handshake, it is ready to serve.
* When a request arrives the existing connection handles it.
* Request Handling process is a cycle like -
 _Read Request-> Parse Request-> Find the Requested Resource(if static) or Execute the dynamic resource (if dynamic) ->prepare response-> send Response_
* Developer who is using this HTTP Server and want to add Dynamic resources (like servlets in java) needs to pass its dynamic functions name and it's URL Patterns. 
# See the Source code of HTTP Server [here](https://github.com/sominshah/HttpServerInC/tree/master/HttpServerInC/webserver/src)
# See the testcase [here](https://github.com/sominshah/HttpServerInC/blob/master/HttpServerInC/webserver/test/testHttpServer.c)
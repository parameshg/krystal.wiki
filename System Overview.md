The system of URL Shortener contains a web application and an API. When given a (typically) long URL, service generates a shorter and unique alias for it.

* When users access a short URL, the system redirects (HTTP 302 by default) to the original URL
* Users are optionally be able to pick a custom short link for their URL (if available)
* Links expires after a standard default timespan
* Users are be able to specify the expiration time
* Users are be able to view how many times a redirection happened for a short URL
* Shortened links are not guessable (not predictable)
* URL redirection happens in real-time with minimal latency

[[images/context.png|context-diagram]]

The system consists for 4 event-sourced microservice viz.,
* User service responsible for user management, authentication and authorization using JWT
* Link service that facilitates link creation, configuration and removal by users
* Redirection service that actually does the work of redirecting shortned URL to its original sources
* Analytics service records and mines link and redirection usage and metrics
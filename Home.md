# Ecommerce Backend
This is a learning project for me to dive deep into backend and .NET and apply it to a real world scenario, in this case a backend for an e-commerce backoffice.

## Why this project
I have been involved in E-Commerce since the beginning of my career, that's how I got in contact with tools such as Prestashop or WooCommerce and a lot of times I have thought to myself, "why is this so annoying" or "why does it work this way" or even "why is this so slow". So the thought of making my own backoffice has always been something I have thought about in my spare time, but now it has become a reality.

Of course I realize I won't be able to make something professional to the level that something like Prestashop works, and I won't be able to make something faster, or with more or better features, but the opportunity to make something practical and real is still there. And that's why I thought of making it myself.


The technical work itself makes it a teaching project, to make myself go beyond the plain REST API development I have tried now in .Net, I want to do things like the pros and evolve and hopefully get some real understanding of how stuff works. 

## Tech Stack
 - .NET
 - PostgreSQL
 - Redis

## Current Status
The current most up to date status is me working on the Auth. The routes for getting `Products`, `Categories`, `VatRate` and `Users` are already done, now its time to work on the login system for the system admins that handle the actual products and will be able to edit them. 

The products is something that needs to load and write to fast, thats why a Redis cache was a obvious choice. I wanted it to feel snappy, and learn about caching and manually invalidating that cache as stuff gets written. I tried making benchmarks of it, but its hard to get proper data due to database warmup times. But the most noticable read was 62ms to 2ms. 

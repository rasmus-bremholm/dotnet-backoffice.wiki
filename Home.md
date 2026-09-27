# Ecommerce Backend
This is a learning project for me to dive deep into backend development and .NET, and apply it to a real-world scenario: in this case, a backend for an e-commerce backoffice.

## Why this project
I have been involved in e-commerce since the beginning of my career. That's how I came into contact with tools such as PrestaShop and WooCommerce, and a lot of times I have thought to myself, "why is this so annoying?", "why does it work this way?" or even "why is this so slow?". So making my own backoffice has always been something I have thought about in my spare time, and now it has become a reality.

Of course, I realize I won't be able to make something as professional as PrestaShop, and I won't be able to make something faster, or with more or better features, but the opportunity to make something practical and real is still there. That's why I decided to build it myself.

The technical work itself makes it a teaching project. I want to go beyond the plain REST API development I have done so far in .NET, do things like the pros, evolve, and hopefully gain a real understanding of how things work.

## Tech Stack
 - .NET
 - PostgreSQL
 - Redis

## Current Status
Right now I'm working on auth. The routes for getting `Products`, `Categories`, `VatRate` and `Users` are already done, so now it's time to work on the login system for the system admins who handle the actual products and will be able to edit them.

Products need to be read and written fast, which is why a Redis cache was an obvious choice. I wanted it to feel snappy, and to learn about caching and manually invalidating the cache as data gets written. I tried benchmarking it, but it's hard to get proper data due to database warm-up times. The most noticeable improvement was a read going from 62ms to 2ms.

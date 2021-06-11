# PHP framework APIs

## Ideas

* Intro
    - My use case: I'm working for a client who are Laravel developers.
    - They want to run many websites, like a SAAS, on some kind of platform.
    - Each website needs its own theme.
    - The theme must be re-usable across sites.
    - The platform must have CMS capabilities (roles, permissions, excellent content handling capabilities i.e. responsive images, WYSIWYG, html escaping of user-inputted content, versioning, etc)
    - Content administration is decoupled, via a custom Angular frontend
* Options for the PHP framework
    - multitenancy
    - CMS (existing? Build own?)
    - multiple re-usable themes
    - dynamic image resizing
    - API (bikeshed it? JSON:API?)
* Evaluated
    - Laravel
    - Symfony
    - Drupal
* Go back go basics: POPOs
    - Creating and unit testing one
    - Properties
    - Enums
    - How Laravel bastardizes POPOs
    - POPOs in Symfony
    - POPOs in Drupal (WHAT)
* Working with APIs is hard
    - "Integrate with this API"
        + Simfy vs Deezer
        + 2 weeks vs 4 hours
* Nicely documented APIs
    - API blueprint
    - OpenAPI spec
* Building an API
    - endpoint structure
    - camelCase or snake_case for properties?
    - handling images (and server-side image resizing)
    - including relationships
    - error response formatting
    - how about we spend time debating all of these things?
        + hasn't anyone gone before us?
        + could we learn from them?
        + or are you smarter than everyone else, you precious snowflake?
* Creating database tables, models/entities and migrations
    - Laravel: manually (?!)
        + Demo InfyOm (create the db table first)
        + Demo the blueprint schema generator thing
        + So...Laravel *does* have typing but it's on the database level (WTF) and there's no easy way to check the migrations folder to check what the current schema is, you have to look AT the DATABASE
    - Symfony: makerbundle (beautiful)
    - Drupal: LOL do it in the UI then export the configuration into code (yaml)
* Seeding data
    - Laravel: super easy
    - Symfony: ?
    - Drupal: LOL nope nope nope nope nope
* Laravel demo
    - Model
    - Returning JSON - it's super easy
        + and rather an inconvenience
    - what if we did this *properly*?
    - Dingo + Fractal
        + api/bikeshed/articles
        + api/fractal/articles
        + api/dingo/articles
    - documentation (swagger)
        + OMG we have to maintain this manually WTF
            * ain't nobody got time for dat
        + define a json schema in a test and validate against that
        + John did write a cool tester which validates the API response against a swagger schema
* Symfony demo
    - Symfony: WTF
        + Load up an article from the database
        + OMG?!?!?!
        + Laravel:
```php
Article::load(1);
$article->title = 'So! Much! Magic!';
$article->save();
```
        + Symfony: oh I'm sorry you'd like a shell? You gotta install that yourself LOL. `composer require-dev theofidry/psysh-bundle`
            * `Article`? Never heard of it.
            * You need to load the entity manager for doctrine.
            * LOL you need the container to load the entity manager.
```php
$em = $container->get('doctrine')->getManager();
$article = $em->getRepository(App\Entity\Article::class)->find(1);
$article->setTitle('What fresh hell is this?');
$em->persist($article);
$em->flush();
```
    - API platform
        + Just integrates nicely with the makerbundle
        + Demo exposing APIs
        + Stays in sync with your code
* Drupal demo
    - Drupal has been fighting a legacy battle for years
    - Use the Contenta distribution
* Theming
    - Laravel: beautiful
    - Symfony: beautiful
    - Drupal: here's a render array LOL if you'd like to change it I recommend:
        + twig debug
        + understanding _alter functions 
* CMS
    - Laravel: October perhaps wait it forked maybe use WinterCMS? Shrug.
    - Symfony: Sulu is incredible but if you want versioning you gotta run another tech stack that's Java good luck LOL
    - Drupal: I was born for this
* Multi-tenancy
    - Laravel: various packages
    - Symfony: no idea how
    - Drupal: Domain Access module



## Presentation description
### APIs in Laravel, Symfony, and Drupal: a comparison

Building an API is easy, working with someone else's API is hard. Following the JSON:API specification helps build standardized APIs and makes automatic documentation easier. As https://jsonapi.org/ says, "If you’ve ever argued with your team about the way your JSON responses should be formatted, JSON:API can be your anti-bikeshedding tool."

This talk shows how to build APIs following the JSON:API spec in Laravel, Symfony, and Drupal. Each platform has its benefits, tradeoffs, and frustrations. I'm especially interested in considering tests, productionizing, and continuous integration when evaluating each platform.

Spoiler: there's no right choice! (You should probably be writing TypeScript-based lambda functions anyway...).

Along the way I'll give my opinionated take on what I like and don't like about each platform. I'll also introduce the context in which I recently evaluated these platforms: a multi-tenanted CMS site with a decoupled admin backend. There are probably many reasons to disagree with the choice I made and I welcome them all!


Roger is a web developer and CTO-wannabe who works at How Might We, a usability consultancy (human-centered design FTW!). He started out as a PHP developer with Drupal 4.6.2 (yes, that's old) until Drupal 7, then it hurt his head too much and he switched to frontend frameworks and pretended he'd never heard of PHP. After a deep dive into Vue and testing, he discovered Laravel which restored some of the joy of server-side coding. Then he discovered Symfony and realised that it's possible to code entities with typed properties (hey Tyler, why use arrays and strings for everything?).

He is currently studying a post-graduate diploma in complexity theory and sustainability at Stellenbosch University and the Sustainability Institute, thanks to the helpfulness of the Cynefin Framework.
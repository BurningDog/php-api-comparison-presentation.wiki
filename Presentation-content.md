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

### Testing

* JSON schema validation
  - with Laravel and PHPUnit
  - Check in with Jon about his method
* Postman
  - schema validation (and why it sucks)
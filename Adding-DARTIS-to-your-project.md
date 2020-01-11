***


Step 1) Download & install php and then composer

Step 2) Open cmd prompt and cd to your webroot

Step 3) run
> php composer require pdglobal/dartis:dev-master

Step 4) In the top of the page(s) where you want to use DARTIS place
> require 'vendor/autoload.php';

Step 5) Add the following namespaces below the line you just added(but before any other code)

> use pdglobal\dartis\math;
>
> use pdglobal\dartis\strings;
>
> use pdglobal\dartis\keys;
>
> use pdglobal\dartis\construct;
>
> use pdglobal\dartis\time;
>
> use pdglobal\dartis\crypt;

Step 6) Start creating some objects and executing the functions inside them


***

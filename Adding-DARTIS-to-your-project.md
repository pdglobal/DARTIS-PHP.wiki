# Composer
***


Step 1) Download & install php and then composer

Step 2) Open cmd prompt and cd to your webroot

Step 3) run
> php composer require pdglobal/dartis:dev-master

Step 4) In the top of the page(s) where you want to use DARTIS place
> require 'vendor/autoload.php';

Step 5) Add the following namespaces below the line you just added(but before any other code)

> use pdglobal\dartis\math,pdglobal\dartis\strings,pdglobal\dartis\keys,pdglobal\dartis\construct, pdglobal\dartis\time,pdglobal\dartis\crypt;

Step 6) Start creating some objects and executing the functions inside them


***

# Clone (.zip or .tar.gz)
***


Step 1) 

> Download this repository as a zip, then extract it to webroot/DARTIS

### OR

> Use git at the commandline to clone the repository into webroot/DARTIS


Step 2) Include 'DARTIS/inc.php'
> #include "DARTIS/inc.php";

Step 3) Start creating some objects and executing the functions inside them

***

> See example function usage in [DARTIS/DARTIS.php](https://github.com/pdglobal/DARTIS-PHP/blob/master/DARTIS.php)

***
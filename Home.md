How to Deploy Laravel App 

create folder "laravel"

move all to "laravel"

move all files from public to / 

Projects directory 

laravel/
css/
js/
... 

Change directory target at index.php file

require __DIR__.'/../vendor/autoload.php';
$app = require_once __DIR__.'/../bootstrap/app.php';

TO : 

require __DIR__.'/laravel/vendor/autoload.php';
$app = require_once __DIR__.'/laravel/bootstrap/app.php';


CREATE SYMBOLIC LINK 

SET ENV 

database.php

Migrate and Seed DB
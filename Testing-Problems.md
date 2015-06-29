I'm having problems running the tests out of the box.  Here is a detailed transcript of me doing a fresh checkout of vinelab/NeoEloquent branch 1.2.5 and having the tests fail.

> tomb@mint-dev ~/vinelab$

> tomb@mint-dev ~/vinelab$ git clone git@github.com:Vinelab/NeoEloquent.git

> Cloning into 'NeoEloquent'...
> remote: Counting objects: 2307, done.
> remote: Total 2307 (delta 0), reused 0 (delta 0), pack-reused 2307
> Receiving objects: 100% (2307/2307), 609.18 KiB | 0 bytes/s, done.
> Resolving deltas: 100% (1198/1198), done.
> Checking connectivity... done.

> tomb@mint-dev ~/vinelab$ cd NeoEloquent/

> tomb@mint-dev (master) ~/vinelab/NeoEloquent$ git checkout 1.2.5

> Branch 1.2.5 set up to track remote branch 1.2.5 from origin.
> Switched to a new branch '1.2.5'

> tomb@mint-dev (1.2.5) ~/vinelab/NeoEloquent$ git pull

> Already up-to-date.

> tomb@mint-dev (1.2.5) ~/vinelab/NeoEloquent$ php --version

> PHP 5.5.9-1ubuntu4.9 (cli) (built: Apr 17 2015 11:44:57)
> Copyright (c) 1997-2014 The PHP Group
> Zend Engine v2.5.0, Copyright (c) 1998-2014 Zend Technologies
>     with Zend OPcache v7.0.3, Copyright (c) 1999-2014, by Zend Technologies

> tomb@mint-dev (1.2.5) ~/vinelab/NeoEloquent$ phpunit --version

> PHPUnit 3.7.28 by Sebastian Bergmann.

> tomb@mint-dev (1.2.5) ~/vinelab/NeoEloquent$ composer --version

> Composer version 1.0-dev (943107cfe717a74aa791f57b87fa514c88582b0d) 2015-06-26 13:40:26

> tomb@mint-dev (1.2.5) ~/vinelab/NeoEloquent$ sudo composer update

> Loading composer repositories with package information
> Updating dependencies (including require-dev)
>   - Installing vinelab/neo4jphp (v0.1.1)
>     Loading from cache

>   - Installing symfony/translation (v2.7.1)
>     Loading from cache

>   - Installing nesbot/carbon (1.20.0)
>     Loading from cache

>   - Installing danielstjules/stringy (1.9.0)
>     Loading from cache

>   - Installing doctrine/inflector (v1.0.1)
>     Loading from cache

>   - Installing illuminate/contracts (v5.1.1)
>     Loading from cache

>   - Installing illuminate/support (v5.1.2)
>     Loading from cache

>   - Installing illuminate/container (v5.1.2)
>     Loading from cache

>   - Installing illuminate/database (v5.1.2)
>     Loading from cache

>   - Installing illuminate/pagination (v5.1.2)
>     Loading from cache

>   - Installing sebastian/version (1.0.6)
>     Loading from cache

>   - Installing sebastian/recursion-context (1.0.0)
>     Loading from cache

>   - Installing sebastian/exporter (1.2.0)
>     Loading from cache

>   - Installing sebastian/environment (1.2.2)
>     Loading from cache

>   - Installing sebastian/diff (1.3.0)
>     Loading from cache

>   - Installing sebastian/comparator (1.1.1)
>     Loading from cache

>   - Installing symfony/yaml (v2.7.1)
>     Loading from cache

>   - Installing doctrine/instantiator (1.0.5)
>     Loading from cache

>   - Installing phpunit/php-text-template (1.2.1)
>     Loading from cache

>   - Installing phpunit/phpunit-mock-objects (2.3.4)
>     Loading from cache

>   - Installing phpunit/php-timer (1.0.6)
>     Loading from cache

>   - Installing phpunit/php-token-stream (1.4.3)
>     Loading from cache

>   - Installing phpunit/php-file-iterator (1.3.4)
>     Loading from cache

>   - Installing phpunit/php-code-coverage (2.1.6)
>     Loading from cache

>   - Installing phpunit/phpunit (4.2.6)
>     Loading from cache

>   - Installing hamcrest/hamcrest-php (v1.2.2)
>     Loading from cache

>   - Installing mockery/mockery (0.9.4)
>     Loading from cache

> symfony/translation suggests installing symfony/config ()
> symfony/translation suggests installing psr/log (To use logging capability in translator)
> illuminate/support suggests installing jeremeamia/superclosure (Required to be able to serialize closures (~2.0).)
> illuminate/support suggests installing symfony/var-dumper (Required to use the dd function (2.7.*).)
> illuminate/database suggests installing doctrine/dbal (Required to rename columns and drop SQLite columns (~2.4).)
> illuminate/database suggests installing fzaninotto/faker (Required to use the eloquent factory builder (~1.4).)
> illuminate/database suggests installing illuminate/console (Required to use the database commands (5.1.*).)
> illuminate/database suggests installing illuminate/events (Required to use the observers with Eloquent (5.1.*).)
> illuminate/database suggests installing illuminate/filesystem (Required to use the migrations (5.1.*).)
> phpunit/php-code-coverage suggests installing ext-xdebug (>=2.2.1)
> phpunit/phpunit suggests installing phpunit/php-invoker (~1.1)
> Writing lock file
> Generating autoload files
> tomb@mint-dev (1.2.5) ~/vinelab/NeoEloquent$ sudo composer require symfony/config 

[.... repeated require for all suggested packages, next composer update is after they have been installed ...]

> tomb@mint-dev (1.2.5) ~/vinelab/NeoEloquent$ sudo composer update

> Loading composer repositories with package information
> Updating dependencies (including require-dev)
> Nothing to install or update
> Generating autoload files

> tomb@mint-dev (1.2.5) ~/vinelab/NeoEloquent$ phpunit

> PHPUnit 4.2.6 by Sebastian Bergmann.

> Configuration read from /home/tomb/vinelab/NeoEloquent/phpunit.xml

> .............................................FF........II......  63 / 267 ( 23%)
> .............II...........II.........................EE........ 126 / 267 ( 47%)
> .........................................EEE................... 189 / 267 ( 70%)
> .............................E................................. 252 / 267 ( 94%)
> ........II.....

> Time: 10.28 seconds, Memory: 32.50Mb

> There were 6 errors:

> 1) Vinelab\NeoEloquent\Tests\Functional\AddDropLabels\AddDropLabelsTest::testAddDropLabelsOnRelated
> Vinelab\NeoEloquent\QueryException: Unable to execute query [500]:
> Headers: Array
> (
>     [Date] =>  Mon, 29 Jun 2015 14:21:16 GMT
>     [Access-Control-Allow-Origin] =>  *
>     [Content-Type] =>  text/html; charset=ISO-8859-1
>     [Cache-Control] =>  must-revalidate,no-cache,no-store
>     [Content-Length] =>  0
>     [Connection] =>  close
>     [Server] =>  Jetty(9.2.4.v20141103)
> )
> Body: Array
> (
> )


> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Connection.php:440
> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Connection.php:196
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Connection.php:359
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Query/Builder.php:1793
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Builder.php:372
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Model.php:1139
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Model.php:1107
> /home/tomb/vinelab/NeoEloquent/tests/functional/AddDropLabelsTest.php:52
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/support/Collection.php:108
> /home/tomb/vinelab/NeoEloquent/tests/functional/AddDropLabelsTest.php:52
> /usr/share/php/PHPUnit/TextUI/Command.php:176
> /usr/share/php/PHPUnit/TextUI/Command.php:129

> 2) Vinelab\NeoEloquent\Tests\Functional\AddDropLabels\AddDropLabelsTest::testDroppingTableLabels
> Vinelab\NeoEloquent\QueryException: Unable to execute query [500]:
> Headers: Array
> (
>     [Date] =>  Mon, 29 Jun 2015 14:21:16 GMT
>     [Access-Control-Allow-Origin] =>  *
>     [Content-Type] =>  text/html; charset=ISO-8859-1
>     [Cache-Control] =>  must-revalidate,no-cache,no-store
>     [Content-Length] =>  0
>     [Connection] =>  close
>     [Server] =>  Jetty(9.2.4.v20141103)
> )
> Body: Array
> (
> )


> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Connection.php:440
> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Connection.php:196
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Connection.php:359
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Query/Builder.php:1793
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Builder.php:372
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Model.php:1139
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Model.php:1107
> /home/tomb/vinelab/NeoEloquent/tests/functional/AddDropLabelsTest.php:52
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/support/Collection.php:108
> /home/tomb/vinelab/NeoEloquent/tests/functional/AddDropLabelsTest.php:52
> /usr/share/php/PHPUnit/TextUI/Command.php:176
> /usr/share/php/PHPUnit/TextUI/Command.php:129

> 3) Vinelab\NeoEloquent\Tests\Functional\Relations\HasMany\HasManyRelationTest::testSyncingModelIds
> Vinelab\NeoEloquent\QueryException: Unable to execute query [500]:
> Headers: Array
> (
>     [Date] =>  Mon, 29 Jun 2015 14:21:19 GMT
>     [Access-Control-Allow-Origin] =>  *
>     [Content-Type] =>  text/html; charset=ISO-8859-1
>     [Cache-Control] =>  must-revalidate,no-cache,no-store
>     [Content-Length] =>  0
>     [Connection] =>  close
>     [Server] =>  Jetty(9.2.4.v20141103)
> )
> Body: Array
> (
> )


> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Connection.php:440
> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Connection.php:196
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Connection.php:359
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Query/Builder.php:1793
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Builder.php:372
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Model.php:1139
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Model.php:1107
> /home/tomb/vinelab/NeoEloquent/tests/functional/HasManyRelationTest.php:33
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/support/Collection.php:108
> /home/tomb/vinelab/NeoEloquent/tests/functional/HasManyRelationTest.php:33
> /usr/share/php/PHPUnit/TextUI/Command.php:176
> /usr/share/php/PHPUnit/TextUI/Command.php:129

> 4) Vinelab\NeoEloquent\Tests\Functional\Relations\HasMany\HasManyRelationTest::testSyncingWithIdsUpdatesModels
> Vinelab\NeoEloquent\QueryException: Unable to execute query [500]:
> Headers: Array
> (
>     [Date] =>  Mon, 29 Jun 2015 14:21:19 GMT
>     [Access-Control-Allow-Origin] =>  *
>     [Content-Type] =>  text/html; charset=ISO-8859-1
>     [Cache-Control] =>  must-revalidate,no-cache,no-store
>     [Content-Length] =>  0
>     [Connection] =>  close
>     [Server] =>  Jetty(9.2.4.v20141103)
> )
> Body: Array
> (
> )


> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Connection.php:440
> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Connection.php:196
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Connection.php:359
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Query/Builder.php:1793
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Builder.php:372
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Model.php:1139
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Model.php:1107
> /home/tomb/vinelab/NeoEloquent/tests/functional/HasManyRelationTest.php:33
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/support/Collection.php:108
> /home/tomb/vinelab/NeoEloquent/tests/functional/HasManyRelationTest.php:33
> /usr/share/php/PHPUnit/TextUI/Command.php:176
> /usr/share/php/PHPUnit/TextUI/Command.php:129

> 5) Vinelab\NeoEloquent\Tests\Functional\Relations\HasMany\HasManyRelationTest::testSyncingWithAttributes
> Vinelab\NeoEloquent\QueryException: Unable to execute query [500]:
> Headers: Array
> (
>     [Date] =>  Mon, 29 Jun 2015 14:21:19 GMT
>     [Access-Control-Allow-Origin] =>  *
>     [Content-Type] =>  text/html; charset=ISO-8859-1
>     [Cache-Control] =>  must-revalidate,no-cache,no-store
>     [Content-Length] =>  0
>     [Connection] =>  close
>     [Server] =>  Jetty(9.2.4.v20141103)
> )
> Body: Array
> (
> )


> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Connection.php:440
> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Connection.php:196
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Connection.php:359
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Query/Builder.php:1793
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Builder.php:372
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Model.php:1139
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/database/Eloquent/Model.php:1107
> /home/tomb/vinelab/NeoEloquent/tests/functional/HasManyRelationTest.php:33
> /home/tomb/vinelab/NeoEloquent/vendor/illuminate/support/Collection.php:108
> /home/tomb/vinelab/NeoEloquent/tests/functional/HasManyRelationTest.php:33
> /usr/share/php/PHPUnit/TextUI/Command.php:176
> /usr/share/php/PHPUnit/TextUI/Command.php:129

> 6) Vinelab\NeoEloquent\Tests\Functional\QueryingRelations\QueryingRelationsTest::testCreatingModelWithMixedRelationsAndPassingCollection
> array_merge(): Argument #2 is not an array

> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Eloquent/Builder.php:783
> /home/tomb/vinelab/NeoEloquent/src/Vinelab/NeoEloquent/Eloquent/Model.php:544
> /home/tomb/vinelab/NeoEloquent/tests/functional/QueryingRelationsTest.php:481
> /usr/share/php/PHPUnit/TextUI/Command.php:176
> /usr/share/php/PHPUnit/TextUI/Command.php:129

> --

> There were 2 failures:

> 1) Vinelab\NeoEloquent\Tests\Eloquent\EloquentBuilderTest::testListsReturnsTheMutatedAttributesOfAModel
> Illuminate\Support\Collection Object (...) does not match expected type "array".

> /home/tomb/vinelab/NeoEloquent/tests/Vinelab/NeoEloquent/Eloquent/BuilderTest.php:167
> /usr/share/php/PHPUnit/TextUI/Command.php:176
> /usr/share/php/PHPUnit/TextUI/Command.php:129

> 2) Vinelab\NeoEloquent\Tests\Eloquent\EloquentBuilderTest::testListsWithoutModelGetterJustReturnTheAttributesFoundInDatabase
> Illuminate\Support\Collection Object (...) does not match expected type "array".

> /home/tomb/vinelab/NeoEloquent/tests/Vinelab/NeoEloquent/Eloquent/BuilderTest.php:177
> /usr/share/php/PHPUnit/TextUI/Command.php:176
> /usr/share/php/PHPUnit/TextUI/Command.php:129

> FAILURES!
> Tests: 267, Assertions: 1070, Failures: 2, Errors: 6, Incomplete: 8.
> tomb@mint-dev (1.2.5) ~/vinelab/NeoEloquent$

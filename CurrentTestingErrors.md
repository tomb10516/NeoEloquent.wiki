`tomb@metal ~/temp$ git clone git@github.com:Vinelab/NeoEloquent.git
Cloning into 'NeoEloquent'...
remote: Counting objects: 2413, done.
remote: Total 2413 (delta 0), reused 0 (delta 0), pack-reused 2413
Receiving objects: 100% (2413/2413), 628.73 KiB | 0 bytes/s, done.
Resolving deltas: 100% (1251/1251), done.
Checking connectivity... done.
tomb@metal ~/temp$ cd NeoEloquent/
tomb@metal (1.2.6) ~/temp/NeoEloquent$ composer update
Loading composer repositories with package information
Updating dependencies (including require-dev)
  - Installing vinelab/neo4jphp (v0.1.1)
    Loading from cache

  - Installing symfony/translation (v2.7.2)
    Loading from cache

  - Installing nesbot/carbon (1.20.0)
    Loading from cache

  - Installing danielstjules/stringy (1.9.0)
    Loading from cache

  - Installing doctrine/inflector (v1.0.1)
    Loading from cache

  - Installing illuminate/contracts (v5.1.1)
    Loading from cache

  - Installing illuminate/support (v5.1.6)
    Loading from cache

  - Installing illuminate/container (v5.1.6)
    Loading from cache

  - Installing illuminate/database (v5.1.6)
    Loading from cache

  - Installing illuminate/pagination (v5.1.6)
    Loading from cache

  - Installing sebastian/version (1.0.6)
    Loading from cache

  - Installing sebastian/recursion-context (1.0.0)
    Loading from cache

  - Installing sebastian/exporter (1.2.0)
    Loading from cache

  - Installing sebastian/environment (1.2.2)
    Loading from cache

  - Installing sebastian/diff (1.3.0)
    Loading from cache

  - Installing sebastian/comparator (1.1.1)
    Loading from cache

  - Installing symfony/yaml (v2.7.2)
    Loading from cache

  - Installing doctrine/instantiator (1.0.5)
    Loading from cache

  - Installing phpunit/php-text-template (1.2.1)
    Loading from cache

  - Installing phpunit/phpunit-mock-objects (2.3.5)
    Loading from cache

  - Installing phpunit/php-timer (1.0.6)
    Loading from cache

  - Installing phpunit/php-token-stream (1.4.3)
    Loading from cache

  - Installing phpunit/php-file-iterator (1.3.4)
    Loading from cache

  - Installing phpunit/php-code-coverage (2.1.8)
    Loading from cache

  - Installing phpunit/phpunit (4.2.6)
    Loading from cache

  - Installing hamcrest/hamcrest-php (v1.2.2)
    Loading from cache

  - Installing mockery/mockery (0.9.4)
    Loading from cache

symfony/translation suggests installing symfony/config ()
symfony/translation suggests installing psr/log (To use logging capability in translator)
illuminate/support suggests installing jeremeamia/superclosure (Required to be able to serialize closures (~2.0).)
illuminate/support suggests installing symfony/var-dumper (Required to use the dd function (2.7.*).)
illuminate/database suggests installing doctrine/dbal (Required to rename columns and drop SQLite columns (~2.4).)
illuminate/database suggests installing fzaninotto/faker (Required to use the eloquent factory builder (~1.4).)
illuminate/database suggests installing illuminate/console (Required to use the database commands (5.1.*).)
illuminate/database suggests installing illuminate/events (Required to use the observers with Eloquent (5.1.*).)
illuminate/database suggests installing illuminate/filesystem (Required to use the migrations (5.1.*).)
phpunit/phpunit suggests installing phpunit/php-invoker (~1.1)
Writing lock file
Generating autoload files
tomb@metal (1.2.6) ~/temp/NeoEloquent$ ./vendor/phpunit/phpunit/phpunit -c phpunit.xml
PHPUnit 4.2.6 by Sebastian Bergmann.

Configuration read from /home/tomb/temp/NeoEloquent/phpunit.xml

.......................................................II......  63 / 267 ( 23%)
.............II...........II................................... 126 / 267 ( 47%)
.................F...F.F.................F....................F 189 / 267 ( 70%)
............................................................... 252 / 267 ( 94%)
........II.....

Time: 14.16 seconds, Memory: 34.75Mb

There were 5 failures:

1) Vinelab\NeoEloquent\Tests\Functional\Relations\BelongsToMany\BelongsToManyRelationTest::testAttachingModelInstance
Failed asserting that Vinelab\NeoEloquent\Eloquent\Edges\EdgeIn Object &00000000587c06830000000063241bf5 (
    'direction' => 'in'
    'finder' => Vinelab\NeoEloquent\Eloquent\Edges\Finder Object &00000000587c06190000000063241bf5 (
        'query' => Vinelab\NeoEloquent\Eloquent\Builder Object &00000000587c068f0000000063241bf5 (
            'mutations' => Array &0 ()
            'query' => Vinelab\NeoEloquent\Query\Builder Object &00000000587c01b50000000063241bf5 (
                'connection' => Vinelab\NeoEloquent\Connection Object &00000000587c00ef0000000063241bf5 (
                    'neo' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5 (
                        'transport' => Everyman\Neo4j\Transport\Curl Object &00000000587c00e80000000063241bf5 (
                            'handle' => resource(803) of type (curl)
                            'scheme' => 'http'
                            'host' => 'localhost'
                            'port' => 7474
                            'path' => '/db/data'
                            'username' => null
                            'password' => null
                        )
                        'entityMapper' => Everyman\Neo4j\EntityMapper Object &00000000587c00c60000000063241bf5 (
                            'client' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5
                        )
                        'entityCache' => Everyman\Neo4j\Cache\EntityCache Object &00000000587c02740000000063241bf5 (
                            'client' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5
                            'cache' => Everyman\Neo4j\Cache\Null Object &00000000587c00c50000000063241bf5 ()
                            'cacheTimeout' => 0
                        )
                        'labelCache' => Everyman\Neo4j\Cache\Variable Object &00000000587c00ec0000000063241bf5 (
                            'items' => Array &1 (
                                'Individual' => Array &2 (
                                    'value' => Everyman\Neo4j\Label Object &00000000587c00db0000000063241bf5 (
                                        'client' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5
                                        'name' => 'Individual'
                                    )
                                    'expire' => 9223372036854775807
                                )
                                'Role' => Array &3 (
                                    'value' => Everyman\Neo4j\Label Object &00000000587c00fd0000000063241bf5 (
                                        'client' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5
                                        'name' => 'Role'
                                    )
                                    'expire' => 9223372036854775807
                                )
                            )
                        )
                        'serverInfo' => Array &4 (
                            'extensions' => Array &5 ()
                            'node' => 'http://localhost:7474/db/data/node'
                            'node_index' => 'http://localhost:7474/db/data/index/node'
                            'relationship_index' => 'http://localhost:7474/db/data/index/relationship'
                            'extensions_info' => 'http://localhost:7474/db/data/ext'
                            'relationship_types' => 'http://localhost:7474/db/data/relationship/types'
                            'batch' => 'http://localhost:7474/db/data/batch'
                            'cypher' => 'http://localhost:7474/db/data/cypher'
                            'indexes' => 'http://localhost:7474/db/data/schema/index'
                            'constraints' => 'http://localhost:7474/db/data/schema/constraint'
                            'transaction' => 'http://localhost:7474/db/data/transaction'
                            'node_labels' => 'http://localhost:7474/db/data/labels'
                            'neo4j_version' => '2.2.3'
                            'version' => Array &6 (
                                'full' => '2.2.3'
                                'major' => '2'
                                'minor' => '2'
                                'release' => '3'
                            )
                        )
                        'openBatch' => null
                        'nodeFactory' => Closure Object &00000000587c00ed00000000632bfd95 (
                            0 => Closure Object &00000000587c00ed00000000632bfd95
                        )
                        'relFactory' => Closure Object &00000000587c00e100000000632bfd95 (
                            0 => Closure Object &00000000587c00e100000000632bfd95
                        )
                    )
                    'transaction' => null
                    'defaults' => Array &7 (
                        'host' => 'localhost'
                        'port' => 7474
                        'username' => null
                        'password' => null
                    )
                    'driverName' => 'neo4j'
                    'pdo' => null
                    'readPdo' => null
                    'reconnector' => null
                    'queryGrammar' => Vinelab\NeoEloquent\Query\Grammars\CypherGrammar Object &00000000587c00e40000000063241bf5 (
                        'selectComponents' => Array &8 (
                            0 => 'matches'
                            1 => 'from'
                            2 => 'with'
                            3 => 'wheres'
                            4 => 'unions'
                            5 => 'columns'
                            6 => 'orders'
                            7 => 'offset'
                            8 => 'limit'
                        )
                        'query' => Vinelab\NeoEloquent\Query\Builder Object &00000000587c01b50000000063241bf5
                        'labelPostfix' => '_neoeloquent_'
                        'tablePrefix' => ''
                    )
                    'schemaGrammar' => null
                    'postProcessor' => null
                    'events' => null
                    'fetchMode' => 5
                    'transactions' => 0
                    'queryLog' => Array &7
                    'loggingQueries' => false
                    'pretending' => false
                    'database' => null
                    'doctrineConnection' => null
                    'tablePrefix' => ''
                    'config' => Array &7
                )
                'client' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5
                'matches' => Array &9 (
                    0 => Array &10 (
                        'type' => 'Relation'
                        'property' => 'id'
                        'direction' => 'in'
                        'relationship' => 'HAS_ROLE'
                        'parent' => Array &11 (
                            'node' => 'individual'
                            'labels' => Array &12 (
                                0 => 'Individual'
                            )
                        )
                        'related' => Array &13 (
                            'node' => 'roles'
                            'labels' => Array &14 (
                                0 => 'Role'
                            )
                        )
                    )
                )
                'with' => Array &9
                'bindings' => Array &9
                'operators' => Array &9
                'grammar' => Vinelab\NeoEloquent\Query\Grammars\CypherGrammar Object &00000000587c00e40000000063241bf5
                'processor' => null
                'aggregate' => null
                'columns' => Array &9
                'distinct' => false
                'from' => Array &9
                'joins' => null
                'wheres' => Array &9
                'groups' => null
                'havings' => null
                'orders' => null
                'limit' => null
                'offset' => null
                'unions' => null
                'unionLimit' => null
                'unionOffset' => null
                'unionOrders' => null
                'lock' => null
                'backups' => Array &9
                'useWritePdo' => false
            )
            'model' => Vinelab\NeoEloquent\Tests\Functional\Relations\BelongsToMany\Role Object &00000000587c00840000000063241bf5 (
                'label' => 'Role'
                'fillable' => Array &15 (
                    0 => 'title'
                )
                'connection' => null
                'table' => null
                'primaryKey' => 'id'
                'perPage' => 15
                'incrementing' => true
                'timestamps' => true
                'attributes' => Array &15
                'original' => Array &15
                'relations' => Array &15
                'hidden' => Array &15
                'visible' => Array &15
                'appends' => Array &15
                'guarded' => Array &15
                'dates' => Array &15
                'dateFormat' => null
                'casts' => Array &15
                'touches' => Array &15
                'observables' => Array &15
                'with' => Array &15
                'morphClass' => null
                'exists' => false
            )
            'eagerLoad' => Array &0
            'macros' => Array &0
            'onDelete' => null
            'passthru' => Array &0
        )
        'connection' => Vinelab\NeoEloquent\Connection Object &00000000587c00ef0000000063241bf5
        'client' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5
    )
    'start' => Everyman\Neo4j\Node Object &00000000587c064e0000000063241bf5 (
        'labels' => null
        'id' => 1217
        'client' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5
        'properties' => Array &16 (
            'title' => 'Master'
            'created_at' => '2015-07-22 00:55:47'
            'updated_at' => '2015-07-22 00:55:47'
        )
        'lazyLoad' => false
        'loaded' => true
    )
    'end' => Everyman\Neo4j\Node Object &00000000587c01b60000000063241bf5 (
        'labels' => null
        'id' => 1216
        'client' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5
        'properties' => Array &17 ()
        'lazyLoad' => true
        'loaded' => false
    )
    'parent' => Vinelab\NeoEloquent\Tests\Functional\Relations\BelongsToMany\User Object &00000000587c00e20000000063241bf5 (
        'label' => 'Individual'
        'fillable' => Array &18 (
            0 => 'name'
        )
        'connection' => null
        'table' => null
        'primaryKey' => 'id'
        'perPage' => 15
        'incrementing' => true
        'timestamps' => true
        'attributes' => Array &18
        'original' => Array &18
        'relations' => Array &18
        'hidden' => Array &18
        'visible' => Array &18
        'appends' => Array &18
        'guarded' => Array &18
        'dates' => Array &18
        'dateFormat' => null
        'casts' => Array &18
        'touches' => Array &18
        'observables' => Array &18
        'with' => Array &18
        'morphClass' => null
        'exists' => true
    )
    'related' => Vinelab\NeoEloquent\Tests\Functional\Relations\BelongsToMany\Role Object &00000000587c06250000000063241bf5 (
        'label' => 'Role'
        'fillable' => Array &19 (
            0 => 'title'
        )
        'connection' => null
        'table' => null
        'primaryKey' => 'id'
        'perPage' => 15
        'incrementing' => true
        'timestamps' => true
        'attributes' => Array &19
        'original' => Array &19
        'relations' => Array &19
        'hidden' => Array &19
        'visible' => Array &19
        'appends' => Array &19
        'guarded' => Array &19
        'dates' => Array &19
        'dateFormat' => null
        'casts' => Array &19
        'touches' => Array &19
        'observables' => Array &19
        'with' => Array &19
        'morphClass' => null
        'exists' => true
    )
    'type' => 'HAS_ROLE'
    'attributes' => Array &20 (
        'created_at' => '2015-07-22 00:55:47'
        'updated_at' => '2015-07-22 00:55:47'
        'id' => 534
    )
    'dates' => Array &20
    'unique' => false
    'primaryKey' => 'id'
    'relation' => Everyman\Neo4j\Relationship Object &00000000587c062f0000000063241bf5 (
        'start' => Everyman\Neo4j\Node Object &00000000587c064e0000000063241bf5
        'end' => Everyman\Neo4j\Node Object &00000000587c01b60000000063241bf5
        'type' => 'HAS_ROLE'
        'id' => 534
        'client' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5
        'properties' => Array &21 (
            'created_at' => '2015-07-22 00:55:47'
            'updated_at' => '2015-07-22 00:55:47'
        )
        'lazyLoad' => false
        'loaded' => true
    )
    'query' => Vinelab\NeoEloquent\Eloquent\Builder Object &00000000587c068f0000000063241bf5
    'connection' => Vinelab\NeoEloquent\Connection Object &00000000587c00ef0000000063241bf5
    'client' => Everyman\Neo4j\Client Object &00000000587c02c00000000063241bf5
) is null.

/home/tomb/temp/NeoEloquent/tests/functional/BelongsToManyRelationTest.php:118

2) Vinelab\NeoEloquent\Tests\Functional\Relations\BelongsToMany\BelongsToManyRelationTest::testDetachingModelById
Failed asserting that Vinelab\NeoEloquent\Eloquent\Edges\EdgeIn Object &00000000587c05f40000000063241bf5 (
    'direction' => 'in'
    'finder' => Vinelab\NeoEloquent\Eloquent\Edges\Finder Object &00000000587c0a3b0000000063241bf5 (
        'query' => Vinelab\NeoEloquent\Eloquent\Builder Object &00000000587c05e20000000063241bf5 (
            'mutations' => Array &0 ()
            'query' => Vinelab\NeoEloquent\Query\Builder Object &00000000587c05380000000063241bf5 (
                'connection' => Vinelab\NeoEloquent\Connection Object &00000000587c04c90000000063241bf5 (
                    'neo' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5 (
                        'transport' => Everyman\Neo4j\Transport\Curl Object &00000000587c05530000000063241bf5 (
                            'handle' => resource(817) of type (curl)
                            'scheme' => 'http'
                            'host' => 'localhost'
                            'port' => 7474
                            'path' => '/db/data'
                            'username' => null
                            'password' => null
                        )
                        'entityMapper' => Everyman\Neo4j\EntityMapper Object &00000000587c05250000000063241bf5 (
                            'client' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5
                        )
                        'entityCache' => Everyman\Neo4j\Cache\EntityCache Object &00000000587c053a0000000063241bf5 (
                            'client' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5
                            'cache' => Everyman\Neo4j\Cache\Null Object &00000000587c05170000000063241bf5 ()
                            'cacheTimeout' => 0
                        )
                        'labelCache' => Everyman\Neo4j\Cache\Variable Object &00000000587c0a220000000063241bf5 (
                            'items' => Array &1 (
                                'Individual' => Array &2 (
                                    'value' => Everyman\Neo4j\Label Object &00000000587c053b0000000063241bf5 (
                                        'client' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5
                                        'name' => 'Individual'
                                    )
                                    'expire' => 9223372036854775807
                                )
                                'Role' => Array &3 (
                                    'value' => Everyman\Neo4j\Label Object &00000000587c05280000000063241bf5 (
                                        'client' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5
                                        'name' => 'Role'
                                    )
                                    'expire' => 9223372036854775807
                                )
                            )
                        )
                        'serverInfo' => Array &4 (
                            'extensions' => Array &5 ()
                            'node' => 'http://localhost:7474/db/data/node'
                            'node_index' => 'http://localhost:7474/db/data/index/node'
                            'relationship_index' => 'http://localhost:7474/db/data/index/relationship'
                            'extensions_info' => 'http://localhost:7474/db/data/ext'
                            'relationship_types' => 'http://localhost:7474/db/data/relationship/types'
                            'batch' => 'http://localhost:7474/db/data/batch'
                            'cypher' => 'http://localhost:7474/db/data/cypher'
                            'indexes' => 'http://localhost:7474/db/data/schema/index'
                            'constraints' => 'http://localhost:7474/db/data/schema/constraint'
                            'transaction' => 'http://localhost:7474/db/data/transaction'
                            'node_labels' => 'http://localhost:7474/db/data/labels'
                            'neo4j_version' => '2.2.3'
                            'version' => Array &6 (
                                'full' => '2.2.3'
                                'major' => '2'
                                'minor' => '2'
                                'release' => '3'
                            )
                        )
                        'openBatch' => null
                        'nodeFactory' => Closure Object &00000000587c055700000000632bfd95 (
                            0 => Closure Object &00000000587c055700000000632bfd95
                        )
                        'relFactory' => Closure Object &00000000587c057900000000632bfd95 (
                            0 => Closure Object &00000000587c057900000000632bfd95
                        )
                    )
                    'transaction' => null
                    'defaults' => Array &7 (
                        'host' => 'localhost'
                        'port' => 7474
                        'username' => null
                        'password' => null
                    )
                    'driverName' => 'neo4j'
                    'pdo' => null
                    'readPdo' => null
                    'reconnector' => null
                    'queryGrammar' => Vinelab\NeoEloquent\Query\Grammars\CypherGrammar Object &00000000587c05100000000063241bf5 (
                        'selectComponents' => Array &8 (
                            0 => 'matches'
                            1 => 'from'
                            2 => 'with'
                            3 => 'wheres'
                            4 => 'unions'
                            5 => 'columns'
                            6 => 'orders'
                            7 => 'offset'
                            8 => 'limit'
                        )
                        'query' => Vinelab\NeoEloquent\Query\Builder Object &00000000587c05380000000063241bf5
                        'labelPostfix' => '_neoeloquent_'
                        'tablePrefix' => ''
                    )
                    'schemaGrammar' => null
                    'postProcessor' => null
                    'events' => null
                    'fetchMode' => 5
                    'transactions' => 0
                    'queryLog' => Array &7
                    'loggingQueries' => false
                    'pretending' => false
                    'database' => null
                    'doctrineConnection' => null
                    'tablePrefix' => ''
                    'config' => Array &7
                )
                'client' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5
                'matches' => Array &9 (
                    0 => Array &10 (
                        'type' => 'Relation'
                        'property' => 'id'
                        'direction' => 'in'
                        'relationship' => 'HAS_ROLE'
                        'parent' => Array &11 (
                            'node' => 'individual'
                            'labels' => Array &12 (
                                0 => 'Individual'
                            )
                        )
                        'related' => Array &13 (
                            'node' => 'roles'
                            'labels' => Array &14 (
                                0 => 'Role'
                            )
                        )
                    )
                )
                'with' => Array &9
                'bindings' => Array &9
                'operators' => Array &9
                'grammar' => Vinelab\NeoEloquent\Query\Grammars\CypherGrammar Object &00000000587c05100000000063241bf5
                'processor' => null
                'aggregate' => null
                'columns' => Array &9
                'distinct' => false
                'from' => Array &9
                'joins' => null
                'wheres' => Array &9
                'groups' => null
                'havings' => null
                'orders' => null
                'limit' => null
                'offset' => null
                'unions' => null
                'unionLimit' => null
                'unionOffset' => null
                'unionOrders' => null
                'lock' => null
                'backups' => Array &9
                'useWritePdo' => false
            )
            'model' => Vinelab\NeoEloquent\Tests\Functional\Relations\BelongsToMany\Role Object &00000000587c05220000000063241bf5 (
                'label' => 'Role'
                'fillable' => Array &15 (
                    0 => 'title'
                )
                'connection' => null
                'table' => null
                'primaryKey' => 'id'
                'perPage' => 15
                'incrementing' => true
                'timestamps' => true
                'attributes' => Array &15
                'original' => Array &15
                'relations' => Array &15
                'hidden' => Array &15
                'visible' => Array &15
                'appends' => Array &15
                'guarded' => Array &15
                'dates' => Array &15
                'dateFormat' => null
                'casts' => Array &15
                'touches' => Array &15
                'observables' => Array &15
                'with' => Array &15
                'morphClass' => null
                'exists' => false
            )
            'eagerLoad' => Array &0
            'macros' => Array &0
            'onDelete' => null
            'passthru' => Array &0
        )
        'connection' => Vinelab\NeoEloquent\Connection Object &00000000587c04c90000000063241bf5
        'client' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5
    )
    'start' => Everyman\Neo4j\Node Object &00000000587c05ef0000000063241bf5 (
        'labels' => null
        'id' => 1226
        'client' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5
        'properties' => Array &16 (
            'title' => 'Master'
            'created_at' => '2015-07-22 00:55:47'
            'updated_at' => '2015-07-22 00:55:47'
        )
        'lazyLoad' => false
        'loaded' => true
    )
    'end' => Everyman\Neo4j\Node Object &00000000587c05ec0000000063241bf5 (
        'labels' => null
        'id' => 1225
        'client' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5
        'properties' => Array &17 ()
        'lazyLoad' => true
        'loaded' => false
    )
    'parent' => Vinelab\NeoEloquent\Tests\Functional\Relations\BelongsToMany\User Object &00000000587c05150000000063241bf5 (
        'label' => 'Individual'
        'fillable' => Array &18 (
            0 => 'name'
        )
        'connection' => null
        'table' => null
        'primaryKey' => 'id'
        'perPage' => 15
        'incrementing' => true
        'timestamps' => true
        'attributes' => Array &18
        'original' => Array &18
        'relations' => Array &18
        'hidden' => Array &18
        'visible' => Array &18
        'appends' => Array &18
        'guarded' => Array &18
        'dates' => Array &18
        'dateFormat' => null
        'casts' => Array &18
        'touches' => Array &18
        'observables' => Array &18
        'with' => Array &18
        'morphClass' => null
        'exists' => true
    )
    'related' => Vinelab\NeoEloquent\Tests\Functional\Relations\BelongsToMany\Role Object &00000000587c05d40000000063241bf5 (
        'label' => 'Role'
        'fillable' => Array &19 (
            0 => 'title'
        )
        'connection' => null
        'table' => null
        'primaryKey' => 'id'
        'perPage' => 15
        'incrementing' => true
        'timestamps' => true
        'attributes' => Array &19
        'original' => Array &19
        'relations' => Array &19
        'hidden' => Array &19
        'visible' => Array &19
        'appends' => Array &19
        'guarded' => Array &19
        'dates' => Array &19
        'dateFormat' => null
        'casts' => Array &19
        'touches' => Array &19
        'observables' => Array &19
        'with' => Array &19
        'morphClass' => null
        'exists' => true
    )
    'type' => 'HAS_ROLE'
    'attributes' => Array &20 (
        'created_at' => '2015-07-22 00:55:47'
        'updated_at' => '2015-07-22 00:55:47'
        'id' => 539
    )
    'dates' => Array &20
    'unique' => false
    'primaryKey' => 'id'
    'relation' => Everyman\Neo4j\Relationship Object &00000000587c05030000000063241bf5 (
        'start' => Everyman\Neo4j\Node Object &00000000587c05ef0000000063241bf5
        'end' => Everyman\Neo4j\Node Object &00000000587c05ec0000000063241bf5
        'type' => 'HAS_ROLE'
        'id' => 539
        'client' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5
        'properties' => Array &21 (
            'created_at' => '2015-07-22 00:55:47'
            'updated_at' => '2015-07-22 00:55:47'
        )
        'lazyLoad' => false
        'loaded' => true
    )
    'query' => Vinelab\NeoEloquent\Eloquent\Builder Object &00000000587c05e20000000063241bf5
    'connection' => Vinelab\NeoEloquent\Connection Object &00000000587c04c90000000063241bf5
    'client' => Everyman\Neo4j\Client Object &00000000587c07850000000063241bf5
) is null.

/home/tomb/temp/NeoEloquent/tests/functional/BelongsToManyRelationTest.php:185

3) Vinelab\NeoEloquent\Tests\Functional\Relations\BelongsToMany\BelongsToManyRelationTest::testSyncingModelIds
Failed asserting that true is false.

/home/tomb/temp/NeoEloquent/tests/functional/BelongsToManyRelationTest.php:232

4) Vinelab\NeoEloquent\Tests\Functional\Relations\HasMany\HasManyRelationTest::testSyncingModelIds
Failed asserting that true is false.

/home/tomb/temp/NeoEloquent/tests/functional/HasManyRelationTest.php:302

5) Vinelab\NeoEloquent\Tests\Functional\Relations\HyperMorphTo\PolymorphicHyperMorphToTest::testDetachingModelById
Failed asserting that an object is empty.

/home/tomb/temp/NeoEloquent/tests/functional/PolymorphicHyperMorphTo.php:278

FAILURES!
Tests: 267, Assertions: 1072, Failures: 5, Incomplete: 8.
`
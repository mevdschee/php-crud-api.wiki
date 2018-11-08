Welcome to the Wiki

## v2 breaking changes

1. Path starts with "records" for data and "columns" for structure
1. Parameter "include" is renamed to "join" and "columns" to "include"
1. Join puts object in place of foreign key values
1. Join can be repeated to indicate multiple include paths
1. Transform=1 by default, no more client lib and condensed output
1. No more streaming output, more powerful handlers

## Feature roadmap

1. Order on diff functions: diff(numeric), dist(geo), diff(date)
1. filter on hasmany or habtm relations
1. Security better explained (csrf, cors)
1. Test case for NaN float
1. Upsert support on edit
1. Multi-schema support (as alternative for multi-database)

## Ideas for related projects

1. Some form of JWT token support (see: https://github.com/mevdschee/php-api-auth)
1. Port to .net core (C#) (see: https://github.com/mevdschee/core-data-api)
1. Port to .net (C#) (see: https://github.com/mevdschee/data-api-dot-net)
1. Port to Go (see: https://github.com/mevdschee/go-crud-api)
1. Port to Java (see: https://github.com/mevdschee/java-crud-api), also full-featured java port (see: https://github.com/kolchagov/java-crud-api)
1. Port to NodeJs (see: https://github.com/mevdschee/js-crud-api)
1. Stored procedure API (see: https://github.com/mevdschee/php-sp-api)
1. PHP CRUD application (see: https://github.com/mevdschee/php-crud-ui)
1. Vue.js CRUD application (see: https://github.com/mevdschee/vue-crud-ui)

## Node Module Functions:
* Create instance (with params?)
* Get stats (Total torrents, total categories)
* Add torrent
* Request scrape for torrent (synchronous or async?)
* String search database
* Browse categories

## Server Wrapper:
* Creates an instance of bitcannon
* Proxies methods through to api routes
* Handles scheduling for workers / auto import / auto scrape / auto whatever

## GUI Wrapper:
* Creates an instance of bitcannon
* Wraps the module with an electron gui
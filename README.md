# Threecommerce_SearchMysql: MySQL search engine for Magento 2 / Mage-OS

Run Magento 2 and Mage-OS **catalog search, layered navigation and category pages on MySQL**, with no OpenSearch or Elasticsearch server to install, update and pay for. The module adds the **MySQL (Threecommerce)** search engine: pick it in the configuration, run the reindex and you are done. It fits small and medium catalogs on shared or managed hosting.

![The MySQL (Threecommerce) engine in the Search Engine field](images/search-mysql-engine.png)

**Compatibility:** Magento Open Source / Adobe Commerce 2.4.4 – 2.4.9 · Mage-OS 1.x / 3.x / 4.x · PHP 8.1 – 8.5 · Luma, Breeze, Hyvä
**License:** free, OSL-3.0 · **Current version:** see [Releases](../../releases)

## Features

- New engine **MySQL (Threecommerce)** in *Stores > Configuration > Catalog > Catalog > Catalog Search > Search Engine*.
- Full-text search on the `catalogsearch_fulltext` index, results by relevance, advanced search.
- **Layered navigation**: attribute filters and price ranges.
- **Multi-word search logic**: OR (more results) or AND (only products with all the words), per store view.
- **Sorting respected**: category pages keep the admin position and the *Sort by* name or price (the core result applier for MySQL engines always forced relevance).
- **Drop-in replacement** for `swissup/module-search-mysql-legacy`: the `lmysql` engine and its search mode are migrated automatically.

![OR or AND mode for multi-word searches](images/search-mysql-multiword.png)

![Category pages sorted by position, name and price](images/search-mysql-sorting.png)

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4+ or Mage-OS
- PHP 8.1 – 8.5
- MySQL 8 or MariaDB 10.4+ (the store database)
- Package: `threecommerce/m2-base`

## Installation

The module is free and distributed through our Composer repository at `repo.threecommerce.it`. Request the credentials from the [product page](https://www.threecommerce.it/en/mysql-search-magento-2?utm_source=github&utm_medium=readme&utm_campaign=magento2-search-mysql), then:

```bash
composer config repositories.threecommerce composer https://repo.threecommerce.it
composer require threecommerce/m2-search-mysql
bin/magento setup:upgrade
bin/magento config:set catalog/search/engine threecommerce_mysql
bin/magento indexer:reindex catalogsearch_fulltext
bin/magento cache:flush
```

Coming from `swissup/module-search-mysql-legacy`: run `composer remove swissup/module-search-mysql-legacy swissup/module-core --no-update` before the `composer require`, then `setup:upgrade` and the reindex. The engine and the search mode are switched for you.

## License

Most of the search code comes from the MySQL search adapter of Magento Open Source 2.3 (© Magento, Inc.), released under the Open Software License 3.0: the module keeps the same license. Changes and new files © Threecommerce.

## Documentation and support

- Product page and user guide (PDF): [threecommerce.it/en/mysql-search-magento-2](https://www.threecommerce.it/en/mysql-search-magento-2?utm_source=github&utm_medium=readme&utm_campaign=magento2-search-mysql)
- [Changelog](CHANGELOG.md) (in Italian)
- Support and custom development: [threecommerce.it/contatti](https://www.threecommerce.it/contatti?utm_source=github&utm_medium=readme&utm_campaign=magento2-search-mysql)

---

*This repository is the public showcase of the module. The package, with its full source code, is distributed through our Composer repository.*

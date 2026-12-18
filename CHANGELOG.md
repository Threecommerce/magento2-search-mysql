# Changelog

Tutte le modifiche rilevanti a questo modulo sono documentate in questo file.

Il formato è basato su [Keep a Changelog](https://keepachangelog.com/it/1.1.0/)
e questo progetto aderisce al [Semantic Versioning](https://semver.org/lang/it/).

## [1.0.0] - 2026-12-17

### Aggiunto
- Prima versione: motore di ricerca **MySQL (Threecommerce)** per Magento 2.4 e Mage-OS. Ricerca nel catalogo,
  navigazione a strati, pagine categoria e ricerca avanzata girano sul database del negozio, senza OpenSearch.
- Logica di ricerca con più parole: OR oppure AND.
- Le pagine categoria rispettano la posizione impostata in admin e l'ordinamento per nome e prezzo.
- Sostituisce `swissup/module-search-mysql-legacy`: la configurazione del motore `lmysql` passa da sola a questo modulo.

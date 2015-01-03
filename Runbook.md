Installation

* vHost anlegen
* amilio auschecken: git clone git@github.com:thorbenheins/miolia.git
* branch auswählen: git checkout develop
* composer installieren: curl -sS https://getcomposer.org/installer | php
* Datenbank anlegen: 
* Abhängigkeiten installieren: ./composer.phar installer
* Datenbankschema anlegen: ./app/console doctrine:schema:create
* (optional) durch robots.txt den Zugriff für die Suchmaschinen sperren
* Fixtures importieren: **todo** (DB und Bilder)
* Cache und Log-Verzeichnis schreibbar machen: chmod -R 777 app/logs/ & chmod -R 777 app/cache/
* statische Inhalte generieren ./app/console assetic:dump


Fertig.
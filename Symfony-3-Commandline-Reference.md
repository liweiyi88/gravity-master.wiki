****Composer update****
php composer.phar

****Update database structure****

bin/console doctrine:schema:update --force

****Clear production cache****

bin/console cache:clear --env=prod



****More details****
bin/console
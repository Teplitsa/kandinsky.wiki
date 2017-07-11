ВП официально поддерживает юнит-тестинг для тем и плагинов через PHPUnit (это главная в PHP библиотека для юнит-тестинга).
Тесты запускаются через WP CLI.

Пруф: https://make.wordpress.org/cli/handbook/plugin-unit-tests/
PHPUnit на гитхабе: https://github.com/sebastianbergmann/phpunit

Особенно удачно получается, если проект хостится на гитхабе - можно при каждом коммите в него автоматически проводить тесты в удалённом окружении с помощью сервиса Travis CI (https://travis-ci.org/). Для open source это бесплатно.
На UNIX-серверах инсталляция WP CLI и интеграция с Travis довольно простая - пара команд (см. ссылку выше).
На вин - см. здесь отдельный мануал: http://deluxeblogtips.com/install-wp-cli-windows/

Сам PHPUnit можно инсталлировать на сайте через phar-файл или композер.
Маны по составлению простого юнит-теста в ВП:
https://neliosoftware.com/blog/introduction-to-unit-testing-in-wordpress-phpunit/
https://pippinsplugins.com/unit-tests-wordpress-plugins-setting-up-testing-suite/
Файл _configDEV.php_ возвращает массив уведомителей для **_production_** режима приложения.
#
По умолчанию содержит:
* [ServerErrorNotifier](https://github.com/peraleks/error-handler/wiki/ServerErrorNotifier),
* [HtmlNotifier](https://github.com/peraleks/error-handler/wiki/HtmlNotifier),
* [TailNotifier](https://github.com/peraleks/error-handler/wiki/TailNotifier) - отключен,
 - отключен.
#
В этом режиме также можно использовать:

***
* **Config**
    * [_configCLI.php_](https://github.com/peraleks/error-handler/wiki/configCLI.php)
    * [_configDEV.php_](https://github.com/peraleks/error-handler/wiki/configDEV.php)
    * _configPROD.php_
    * [_main.php_](https://github.com/peraleks/error-handler/wiki/main.php)
***
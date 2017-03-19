Файл _configDEV.php_ возвращает массив уведомителей для **_development_** режима приложения.
#
По умолчанию содержит:
* [BrowserConsoleNotifier](https://github.com/peraleks/error-handler/wiki/BrowserConsoleNotifier),
* [HtmlNotifier](https://github.com/peraleks/error-handler/wiki/HtmlNotifier),
* [TailNotifier](https://github.com/peraleks/error-handler/wiki/TailNotifier) - отключен,
* [FileNotifier](https://github.com/peraleks/error-handler/wiki/FileNotifier) - отключен.
#
В этом режиме также можно использовать: --

***
* **Config**
    * [_configCLI.php_](https://github.com/peraleks/error-handler/wiki/configCLI.php)
    * _configDEV.php_
    * [_configPROD.php_](https://github.com/peraleks/error-handler/wiki/configPROD.php)
    * [_main.php_](https://github.com/peraleks/error-handler/wiki/main.php)
***
Выводит ошибки в консоль браузера.
***
![][alert] Если вы используете в вашем приложении [fastcgi_finish_request()](http://php.net/manual/ru/function.fastcgi-finish-request.php) для завершения обработки запроса, то в режиме `'deferredView'` ошибки не будут отображены в консоли браузера, так как их вывод будет осуществляться после завершения соединения.
Чтобы избежать этого предварительно сделайте вывод накопленных ошибок.
```php
    \Peraleks\ErrorHandler\Core\ErrorHandler::instance()->invokeDeferred();
    fastcgi_finish_request();
```
***
```php
    \Peraleks\ErrorHandler\Notifiers\BrowserConsoleNotifier::class => [
        'enabled'        => E_ALL,
        'deferredView'   => true,
        'handleTrace'    => $trace,
//        'phpNativeTrace' => true,
        'console'        => 'log',
    ],
```
| _параметр_ | _тип_ | _значение_ |
|-|-|-|
| 'enabled' | `int` | Уведомитель включен для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)).<br>**Выключить** уведомитель: `0`, или закомментировать. | 
| 'deferredView' | `bool`| Отложенный показ ошибок. Во время выполнения скрипта ошибки аккумулируются, а отправляются в браузер в самом конце вывода. Это избавит от возможной ошибки отправленных заголовков (_"Cannot add header information - headers already sent"_).<br> **Выключить**: `false`, или закомментировать. |
| 'handleTrace' | `int` | Обрабатывать (форматировать) стек вызовов для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)). Переменная `$trace` задаётся в главном файле конфигурации - [_main.php_](https://github.com/peraleks/error-handler/wiki/main.php).<br> **Выключить**: `0`, или закомментировать. |
| 'phpNativeTrace' | `bool` | Показывать стандартный для PHP формат стека вызовов, вместо формата уведомителя.<br> **Выключить**: `false`, или закомментировать.  |
| 'console' | `string` | Раздел консоли, в который будут выводится ошибки.<br> **Допустимые значения:**  `error`, `warn`, `info`, `log`, `debug`.<br> **По умолчанию:** `log`. |
***
![](https://cloud.githubusercontent.com/assets/19615952/24007186/e85ffdfc-0a7e-11e7-990a-0569aba6d37e.png)
***

[alert]: https://cloud.githubusercontent.com/assets/19615952/24034690/6bec42be-0b03-11e7-872e-2497d64b8335.png
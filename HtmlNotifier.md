Выводит ошибки в браузер в виде HTML.
***
![][alert] Если вы используете в вашем приложении [fastcgi_finish_request()](http://php.net/manual/ru/function.fastcgi-finish-request.php) для завершения обработки запроса, то в режиме `'deferredView'` ошибки не будут отображены в браузере, так как их вывод будет осуществляться после завершения соединения.
Чтобы избежать этого предварительно сделайте вывод накопленных ошибок.
```php
    \Peraleks\ErrorHandler\Core\ErrorHandler::instance()->invokeDeferred();
    fastcgi_finish_request();
```
***
```php
    \Peraleks\ErrorHandler\Notifiers\HtmlNotifier::class => [
        'enabled'       => E_ALL,
        'deferredView'  => true,
        'hideView'      => true,
        'handleTrace'   => $trace,
//        'simpleTrace'   => true,
        'hideTrace'     => true,
        'fontSize'      => 15,
        'stringLength'  => 80,
        'tooltipLength' => 1000,
        'arrayLevel'    => 2,
    ],
```
| _параметр_ | _тип_ | _значение_ |
|-|-|-|
| 'enabled' | `int` | Уведомитель включен для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)).<br>**Выключить** уведомитель: `0`, или закомментировать. | 
| 'deferredView' | `bool`| Отложенный показ ошибок. Во время выполнения скрипта ошибки аккумулируются, а отправляются в браузер в самом конце вывода. Это избавит от возможной ошибки отправленных заголовков (_"Cannot add header information - headers already sent"_). Ошибки компонуются в отдельный html-слой и не пересекаются с вёрсткой страницы.<br> **Выключить**: `false`, или закомментировать. |
| 'hideView' | `bool`| Определяет поведение отображения ошибок при включенном 'deferredView'. `true` - при выводе страницы ошибки будут скрыты. `false` - при выводе слой с ошибками будет показан, страница - скрыта. Переключение между страницей и просмотром ошибок осуществляется при помощи зелёной кнопки у левого края страницы.<br> **Выключить**: `false`, или закомментировать. |
| 'handleTrace' | `int` | Обрабатывать (форматировать) стек вызовов для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)). Переменная `$trace` задаётся в главном файле конфигурации - [_main.php_](https://github.com/peraleks/error-handler/wiki/main.php).<br> **Выключить**: `0`, или закомментировать. |
| 'simpleTrace' | `bool` | Показывать стек вызовов без подробного описания параметров, только их количество.<br> **Выключить**: `false`, или закомментировать.  |
| 'hideTrace' | `bool` | Определяет поведение отображения таблицы стека вызовов. `true`- будет скрытa. `false`- будет развёрнута. Свернуть или развернуть таблицу стека вызовов можно при помощи кнопки **trace**. <br> **Выключить**: `false`, или закомментировать.  |
***
![](https://cloud.githubusercontent.com/assets/19615952/24006581/4bed250e-0a7d-11e7-90c7-e01d614d5b9c.png)
![](https://cloud.githubusercontent.com/assets/19615952/24013238/cbc46454-0a91-11e7-85f1-2fcddcdb2e1c.png)
***

[alert]: https://cloud.githubusercontent.com/assets/19615952/24034690/6bec42be-0b03-11e7-872e-2497d64b8335.png
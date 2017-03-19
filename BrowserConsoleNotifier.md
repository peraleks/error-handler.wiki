Выводит ошибки в консоль браузера.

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
| 'enabled' | `int` | уведомитель включен для этих ошибок. Значение - битовая маска ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)). **Выключить** для всех ошибок: `int 0`, или закомментировать. | 
| 'deferredView' | `bool` | Отложенный показ ошибок. Во время выполнения скрипта ошибки аккумулируются, а отправляются в браузер в самом конце вывода. Это избавляет от возможной ошибки отправленных заголовков (_"Cannot add header information - headers already sent"_). **Выключить**: `false`, или закомментировать. |
| 'handleTrace' | `int` | - обрабатывать (форматировать) стек вызовов для этих ошибок. Значение - битовая маска ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)). Выключить для всех ошибок: `int 0`, или закомментировать. |

**'phpNativeTrace'**
#
**'console'**
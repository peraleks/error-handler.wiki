Выводит ошибки в браузер в виде HTML.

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
| 'deferredView' | `bool`| Отложенный показ ошибок. Во время выполнения скрипта ошибки аккумулируются, а отправляются в браузер в самом конце вывода. Это избавит от возможной ошибки отправленных заголовков (_"Cannot add header information - headers already sent"_).<br> **Выключить**: `false`, или закомментировать. |
| 'handleTrace' | `int` | Обрабатывать (форматировать) стек вызовов для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)).<br> **Выключить**: `0`, или закомментировать. |
| 'phpNativeTrace' | `bool` | Показывать стандартный для PHP формат стека вызовов, вместо формата уведомителя.<br> **Выключить**: `false`, или закомментировать.  |
| 'console' | `string` | Раздел консоли, в который будут выводится ошибки.<br> **Допустимые значения:**  `error`, `warn`, `info`, `log`, `debug`.<br> **По умолчанию:** `log`. |
***
![](https://cloud.githubusercontent.com/assets/19615952/24006581/4bed250e-0a7d-11e7-90c7-e01d614d5b9c.png)
![](https://cloud.githubusercontent.com/assets/19615952/24013238/cbc46454-0a91-11e7-85f1-2fcddcdb2e1c.png)
***
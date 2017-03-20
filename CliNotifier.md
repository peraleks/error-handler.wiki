Выводит ошибки в терминал в виде цветного текста.

```php
    \Peraleks\ErrorHandler\Notifiers\CliNotifier::class => [
        'enabled'      => E_ALL,
        'handleTrace'  => $trace,
        'simpleTrace'  => true,
        'stringLength' => 80,
    ],
```

| _параметр_ | _тип_ | _значение_ |
|-|-|-|
| 'enabled' | `int` | Уведомитель включен для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)).<br>**Выключить** уведомитель: `0`, или закомментировать. | 
| 'handleTrace' | `int` | Обрабатывать (форматировать) стек вызовов для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)). Переменная `$trace` задаётся в главном файле конфигурации - [_main.php_](https://github.com/peraleks/error-handler/wiki/main.php).<br> **Выключить**: `0`, или закомментировать. |
| 'simpleTrace' | `bool` | Показывать стек вызовов без подробного описания параметров, только их количество.<br> **Выключить**: `false`, или закомментировать.  |
| 'stringLength' | `int` | Максимальная длинна  значений строковых параметров при выводе подробного стека вызовов.<br> **По умолчанию:** `80`. |
***
![](https://cloud.githubusercontent.com/assets/19615952/24013974/40525e28-0a94-11e7-8608-cdf85dc2b2a3.png)
***
![](https://cloud.githubusercontent.com/assets/19615952/24089880/4e831540-0d4c-11e7-9ea8-09c0d983678b.png)
***
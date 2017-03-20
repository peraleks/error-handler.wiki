Записывает (логирует) ошибку в файл.
```php
    \Peraleks\ErrorHandler\Notifiers\FileNotifier::class => [
        'enabled'        => E_ALL,
        'handleTrace'    => $trace,
        'phpNativeTrace' => true,
        'timeFormat'     => 'd-M-o H:i:s O',
        'file'           => $_SERVER['DOCUMENT_ROOT'].'/error_php.log',
    ]
```
| _параметр_ | _тип_ | _значение_ |
|-|-|-|
| 'enabled' | `int` | Уведомитель включен для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)).<br>**Выключить** уведомитель: `0`, или закомментировать. | 
| 'handleTrace' | `int` | Обрабатывать (форматировать) стек вызовов для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)). Переменная `$trace` задаётся в главном файле конфигурации - [_main.php_](https://github.com/peraleks/error-handler/wiki/main.php).<br> **Выключить**: `0`, или закомментировать. |
| 'phpNativeTrace' | `bool` | Показывать стандартный для PHP формат стека вызовов, вместо формата уведомителя.<br> **Выключить**: `false`, или закомментировать.  |
| 'timeFormat' | `string` | Формат времени ([см. date()](http://php.net/manual/ru/function.date.php)).<br> **По умолчанию:**  `d-M-o H:i:s O`. |
| 'file' | `string` | Полное имя файла, куда будут записаны ошибки.<br> **По умолчанию:**  должен быть обязательно задан, иначе будет сгенерировано внутренне исключение: _"FileNotifier: the property 'file'=> must be defined_", и уведомитель будет пропущен. |
***
![](https://cloud.githubusercontent.com/assets/19615952/24090403/d30f5478-0d50-11e7-809b-813d92dcb320.png)
***
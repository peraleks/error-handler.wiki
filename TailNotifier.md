Записывает форматированные ошибки в файл, которые можно просматривать в терминале с помощью команды `tail -f`. Сокращает запись повторяющейся ошибки.<br>
Расширяет [CliNotifier](https://github.com/peraleks/error-handler/wiki/CliNotifier).

```php
    \Peraleks\ErrorHandler\Notifiers\TailNotifier::class => [
//        'enabled'      => E_ALL,
        'handleTrace'  => $trace,
        'simpleTrace'  => true,
        'stringLength' => 80,
        'timeFormat'   => 'H:i:s',
        'file'         => $_SERVER['DOCUMENT_ROOT'].'/tail_error.log',
    ]
```
| _параметр_ | _тип_ | _значение_ |
|-|-|-|
| 'enabled' | `int` | Уведомитель включен для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)).<br>**Выключить** уведомитель: `0`, или закомментировать. | 
| 'handleTrace' | `int` | Обрабатывать (форматировать) стек вызовов для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)). Переменная `$trace` задаётся в главном файле конфигурации - [_main.php_](https://github.com/peraleks/error-handler/wiki/main.php).<br> **Выключить**: `0`, или закомментировать. |
| 'simpleTrace' | `bool` | Показывать стек вызовов без подробного описания параметров, только их количество.<br> **Выключить**: `false`, или закомментировать.  |
| 'timeFormat' | `string` | Формат времени ([см. date()](http://php.net/manual/ru/function.date.php)).<br> **По умолчанию:**  `H:i:s`. |
| 'file' | `string` | Полное имя файла, куда будут записаны ошибки.<br> **По умолчанию:**  должен быть обязательно задан, иначе будет сгенерировано внутренне исключение: _"TailNotifier: the property 'file'=> must be defined_", и уведомитель будет пропущен. |

***
![2017-03-20_120250](https://cloud.githubusercontent.com/assets/19615952/24093514/3c1bdd06-0d65-11e7-8f66-0803551b5848.png)
***
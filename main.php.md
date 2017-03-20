Файл _main.php_ является главным конфигурационным файлом. Его полное имя должно быть передано в `\Peraleks\ErrorHandler\Core\ErrorHandler::instance($file)` при подключении **_ErrorHandler_**.

#### Определение режимов: **_development_**, **_production_** и **_cli_**.
**_ErrorHandler_** использует отложенную инициализацию конфигурации. То есть конфигурационные файлы будут подключены в скрипт только после того как произойдёт первая ошибка.

**_Development_** режим задаётся при помощи глобальной константы **'DEVELOPMENT_MODE'**.<br>
Имя константы может быть любым и задаётся во второй строке.
```php
define('DEVELOPMENT_MODE', true);

$modeConstant = 'DEVELOPMENT_MODE';
```
Для чего это нужно?

Во первых сама константа нужна для отложенной инициализации **режима**.

Например в вашем проекте уже есть общий конфигурационный файл, в котором определяется **режим** работы для всего приложения. Если для этого вы уже используете глобальную константу, то строку  `define('DEVELOPMENT_MODE', true);` вы можете просто удалить, а переменной `$modeConstant` присвоить имя вашей константы.

До тех пор пока константа не определена и не равна **_true_**, **_ErrorHandler_** будет работать в **_production_** режиме.

Если вы инициализируете **режим** работы приложения каким-то другим способом, то можете просто перенести строку `define('DEVELOPMENT_MODE', true);` в ваш общий конфигурационный файл, чтобы все важные настройки были собраны в одном месте.

Так же вы можете просто оставить всё как есть и задавать **режим** для **_ErrorHandler_** отдельно от настроек вашего приложения. 


Далее в файле _main.php_ реализована логика выбора **режима**.
```php
if (PHP_SAPI === 'cli') {
    $config = __DIR__.'/configCLI.php';
} elseif (defined($modeConstant) && true === constant($modeConstant)) {
    $config = __DIR__.'/configDEV.php';
    $mode = 'dev';
} else {
    $config = __DIR__.'/configPROD.php';
}
```
Здесь всё достаточно просто, как вы видите. В зависимости от **режима**, переменной `$config` присваивается полное имя дополнительного конфигурационного файла. Этот файл будет подключен ниже.

![][alert] Для того, чтобы инвертировать константу **'DEVELOPMENT_MODE'** в **'PRODUCTION_MODE'**, надо поменять местами строчки `$config = __DIR__.'/configDEV.php';` и `$config = __DIR__.'/configPROD.php';`<br>
Конечно же вы вправе написать полностью свою собственную логику выбора **режима**. Например в зависимости от IP-адреса или типа клиента, cookie и т.д.

```php
$trace = E_ERROR | E_RECOVERABLE_ERROR;
```
В этой строке переменной `$trace` присваивается [битовая маска](http://php.net/manual/ru/language.operators.bitwise.php),
определяющая для каких ошибок надо показать стек вызовов. Переменная будет использована в дополнительных подключаемых файлах (_configCLI.php_, _configDEV.php_, _configPROD.php_).

Далее формируется и возвращается массив конфигурации.
```php
return [
    'SELF_LOG_FILE'   => '',
    'ERROR_REPORTING' => E_ALL,
    'APP_DIR'         => 'default',
    'NOTIFIERS'       => require $config,
    'MODE'            => $mode ?? 'prod',
];
```
| _параметр_ | _тип_ | _значение_ |
|-|-|-|
| 'SELF_LOG_FILE' | `string` | Задаёт полное имя файла, в который **_ErrorHandler_** будет записывать свои внутренние ошибки. Если передана пустая строка,  будет назначено значение **по умолчанию:** `$_SERVER['DOCUMENT_ROOT']. '/error_handler_xxxxxxxxxx.log`, где `xxxxxxxxxx` crc32-хеш, добавленный из соображений безопасности. | 
| 'ERROR_REPORTING' | `int`| Битовая маска, определяющая какие ошибки будут обработаны. Аналогия [error_reporting](http://php.net/manual/ru/errorfunc.configuration.php#ini.error-reporting) в PHP.<br> **Имеет приоритет** над параметром уведомителей `'enadle'`, но может быть им понижен.<br> **Выключить все ошибки**: `0`. |
| 'APP_DIR' | `string` | Полный путь к корневой папке вашего приложения. Используется уведомителями для сокращённого показа имён файлов в отчёте (для удобства), и больше ни на что не влияет. Если передана строка 'default' будет назначено **значение по умолчанию:** `dirname($_SERVER['DOCUMENT_ROOT'])`. |
| 'NOTIFIERS' | `array` | Массив уведомителей, который вернёт один из подключенных конфигурационных файлов (_configCLI.php_, _configDEV.php_, _configPROD.php_).  |
| 'MODE' | `string` | Требуется только для внутреннего обработчика ошибок. Если передана строка `'dev'` внутренняя ошибка будет не только записана в лог-файл но и показана в браузере.<br> **По умолчанию:** `prod`. |

***
* **Config**
    * [_configCLI.php_](https://github.com/peraleks/error-handler/wiki/configCLI.php)
    * [_configDEV.php_](https://github.com/peraleks/error-handler/wiki/configDEV.php)
    * [_configPROD.php_](https://github.com/peraleks/error-handler/wiki/configPROD.php)
    * _main.php_
***
 
[alert]: https://cloud.githubusercontent.com/assets/19615952/24034690/6bec42be-0b03-11e7-872e-2497d64b8335.png
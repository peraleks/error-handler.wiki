### Быстрое подключение
Если вы хотите быстро подключить **_ErrorHandler_** к вашему скрипту, например для теста, достаточно добавить строку следующего вида:
```php
require __DIR__.'/vendor/peraleks/error-handler/src/register_error_handler.inc';
```
В случае, если вы произвели установку из архива, скорректируйте путь к файлу **register_error_handler.inc** соответствующим образом.

![][alert] **_ErrorHandler_** _не может обработать ошибку_ **E_COMPILE_ERROR** _и исключение_ **ParseError**, _если они были
сгенерированы в том же файле, где_ **_ErrorHandler_** _был подключен._
***
### Стандартное подключение
* Скопируйте папку **/vendor/peraleks/error-handler/src/Config** в удобное для вас место.
* Скопируйте код из файла **/vendor/peraleks/error-handler/src/register_error_handler.inc** в ваш индексный файл.
* Скорректируйте пути к файлу загрузчика классов и конфигурации. Например если у вас получилась такая структура папок:

    * **Application_folder**
        * **Config**
        * **vendor**
        * _index.php_

Код будет выглядеть так:
```php
require __DIR__.'/vendor/peraleks/error-handler/src/Autoload/ClassLoader.php';

(new \Peraleks\ErrorHandler\Autoload\ClassLoader);

\Peraleks\ErrorHandler\Core\ErrorHandler::instance(__DIR__.'/Config/main.php');
```
***
### Логирование перехваченных ошибок
Для логирования ошибок можно воспользоваться методом `Peraleks\ErrorHandler\Core\ErrorHandler::exception()`,
передав первым параметром объект **\Throwable**, а вторым - строку, которую уведомители воспримут как тип ошибки,
и обработают соответствующим образом.

Например:
```php
use Peraleks\ErrorHandler\Core\ErrorHandler;

try {
$dbh = new \PDO('mysql:host=localhost;dbname=test', 'user', 'pass');
} catch (\Throwable $e) {
    ErrorHandler::instance()->exception($e, 'Database connection error');
    // ... далее какая-то логика обработки ошибки 
}
```
**HtmlNotifier** отобразит это исключение так:

![](https://cloud.githubusercontent.com/assets/19615952/24044212/6d19a096-0b2b-11e7-8575-48908462f687.png)

Но вы спросите: "Какое отношение к логированию имеет **HtmlNotifier**, выводящий ошибку в браузер?"

И действительно - никакого.

Ответ кроется в архитектуре **_ErrorHandler_**.<br>
Дело в том, что в задачи метода `Peraleks\ErrorHandler\Core\ErrorHandler::exception()` не входит логирование.
Этот метод вообще назначен глобальным обработчиком исключений при помощи функции `set_exception_handler()`.
Он просто передаёт значения своих параметров дальше.

Значения попадают в объект-обёртку **Peraleks\ErrorHandler\Core\errorObject**. И если вторым параметром передана строка, **errorObject** отмечает, что ошибка предназначена для логирования.<br>
Далее, **_ErrorHandler_** видя, что ошибка предназначена для логирования, перед запуском каждого уведомителя, проверяет игнорирует ли тот ошибки данного типа. Если - да, то пропускает этого уведомителя.<br>
По умолчанию такие ошибки игнорирует только уведомитель **Peraleks\ErrorHandler\Notifiers\ServerErrorNotifier**, который запускается в **_production_** режиме. В его задачи входит отправка HTTP заголовка с кодом 500 и показ страницы ошибки пользователю и остановка выполнения скрипта. Все остальные уведомители обработают эту ошибку.

Вот и получается, что в **_development_** режиме такая ошибка отобразится в браузере, а в **_production_** - попадёт только в лог. Потому, что для  **_production_** режима в конфигурации заданы только два обработчика: **Peraleks\ErrorHandler\Notifiers\ServerErrorNotifier** и **Peraleks\ErrorHandler\Notifiers\FileNotifier**.
Первый будет проигнорирован,а второй отработает.

Данное поведение обусловлено настройками конфигурации и, при желании, может быть изменено на диаметрально противоположное.
## [[Error testing|Error testing]]

[alert]: https://cloud.githubusercontent.com/assets/19615952/24034690/6bec42be-0b03-11e7-872e-2497d64b8335.png
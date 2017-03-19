### Быстрое подключение
Если вы хотите быстро подключить **_ErrorHandler_** к вашему скрипту, например для теста, достаточно добавить строку следующего вида:
```php
require __DIR__.'/vendor/peraleks/error-handler/src/register_error_handler.inc';
```
В случае, если вы произвели установку из архива, скорректируйте путь к файлу **register_error_handler.inc** соответствующим образом.

![][alert] **_ErrorHandler_** _не может обработать ошибку_ **E_COMPILE_ERROR** _и исключение_ **ParseError**, _если они были сгенерированы в том же файле, где_ **_ErrorHandler_** _был подключен._
***
### Стандартное подключение
* Скопируйте папку **/vendor/peraleks/error-handler/src/Config** в удобное для вас место.
* Скопируйте код из файла **/vendor/peraleks/error-handler/src/register_error_handler.inc** в ваш индексный файл.
* Скорректируйте пути к файлу загрузчика классов и конфигурации.

Например, если у вас получилась такая структура папок:

    * **Application_folder**
        * **Config**
        * **vendor**
        * _index.php_

Код должен выглядеть так:
```php
require __DIR__.'/vendor/peraleks/error-handler/src/Autoload/ClassLoader.php';

(new \Peraleks\ErrorHandler\Autoload\ClassLoader);

\Peraleks\ErrorHandler\Core\ErrorHandler::instance(__DIR__.'/Config/main.php');
```
***
### Логирование перехваченных исключений
Часто возникает потребность просто залогировать ошибку, пойманную конструкцией `try {} catch ()`.<br>
Для этого можно воспользоваться методом ` Peraleks\ErrorHandler\Core\ErrorHandler::instance()->exception()`, передав первым параметром объект **\Throwable**, а вторым - строку, которую уведомители воспримут как тип ошибки, и отобразят соответствующим образом.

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

Всё дело в архитектуре **_ErrorHandler_**.

В задачи метода `Peraleks\ErrorHandler\Core\ErrorHandler::instance()->exception()` не входит логирование.
Этот метод вообще назначен глобальным обработчиком исключений при помощи функции [set_exception_handler()](http://php.net/manual/ru/function.set-exception-handler.php).
Он просто передаёт значения своих параметров дальше.

Значения попадают в объект-обёртку **errorObject**. И если вторым параметром передана строка, **errorObject** отмечает, что ошибка предназначена для логирования.

Далее, **_ErrorHandler_** видя, что ошибка предназначена для логирования, перед запуском каждого уведомителя, проверяет игнорирует ли тот ошибки данного типа. Если - да, то пропускает этого уведомителя.

По умолчанию такие ошибки игнорирует только уведомитель **ServerErrorNotifier**, который запускается в **_production_** режиме. В его задачи входит отправка HTTP заголовка с кодом 500, показ страницы ошибки пользователю и остановка выполнения скрипта. Все остальные уведомители обработают эту ошибку.

Вот и получается, что в **_development_** режиме такая ошибка отобразится в браузере и разработчик сразу увидит её, а в **_production_** - попадёт только в лог. Потому, что для  **_production_** режима в конфигурации заданы только два уведомителя: **ServerErrorNotifier** и **FileNotifier**.<br>
Первый будет проигнорирован, а второй отработает.

![](https://cloud.githubusercontent.com/assets/19615952/24048807/10a4c358-0b3b-11e7-972a-82d5ba28d8f6.png)

![][alert] Данное поведение обусловлено настройками конфигурации и, при желании, может быть изменено вплоть до диаметрально противоположного.
***
### Callbak в shutdown_function
**_ErrorHandler_** предоставляет возможность выполнения пользовательских функций обратного вызова в ErrorHandler::shutdown(), которая зарегистрирована при помощи [register_shutdown_function](http://php.net/manual/ru/function.register-shutdown-function.php), и выполняется каждый раз при завершении работы скрипта.

Для чего это сделано?


Когда нужно организовать какой-либо функционал, который будет срабатывать каждый раз при завершении скрипта, некоторые разработчики используют **_shutdown_function_**. Таких функций можно зарегистрировать несколько. Все они выполнятся в порядке очереди.

Но есть некоторая особенность: пользовательские обработчики ошибок и исключений, зарегистрированные в скрипте не будут работать внутри таких функций.

Соответственно **_ErrorHandler_** не сможет обработать ошибки в **_shutdown_function_** зарегистрированной пользователем.
Поэтому вам не стоит регистрировать ещё одну **_shutdown_function_**, а можно просто добавить сallbak, воспользовавшись методом:
```php
Peraleks\ErrorHandler\Core\ErrorHandler::instance()->addUserCallback(callable $callback)
```
А вот внутри вашей сallbak ошибки будут обработаны.

![][alert] Так как сallbak выполняется внутри  **_shutdown_function_**, фатальные ошибки и **E_COMPILE_WARNING** не могут быть обработаны.
## [[Error testing|Error testing]]

[alert]: https://cloud.githubusercontent.com/assets/19615952/24034690/6bec42be-0b03-11e7-872e-2497d64b8335.png
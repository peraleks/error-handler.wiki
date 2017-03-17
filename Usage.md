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
**HtmlNotifier** отобразит эту ошибку так:

![](https://cloud.githubusercontent.com/assets/19615952/24044212/6d19a096-0b2b-11e7-8575-48908462f687.png)


## [[Error testing|Error testing]]

[alert]: https://cloud.githubusercontent.com/assets/19615952/24034690/6bec42be-0b03-11e7-872e-2497d64b8335.png
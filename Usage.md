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

## [[Error testing|Error testing]]

[alert]: https://cloud.githubusercontent.com/assets/19615952/24034690/6bec42be-0b03-11e7-872e-2497d64b8335.png
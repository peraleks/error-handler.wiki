Выводит в браузер страницу, уведомляющую пользователя о том, что на сервере произошла ошибка. Так же отсылает соответствующие заголовки.<br>
```php

$error500 = E_ERROR | E_PARSE | E_CORE_ERROR | E_COMPILE_ERROR | E_USER_ERROR | E_RECOVERABLE_ERROR;

    \Peraleks\ErrorHandler\Notifiers\ServerErrorNotifier::class => [
        'enabled'       => $error500,
        'ignoreLogType' => true,
        'header'        => 'HTTP/1.1 500 Internal Server Error',
        'includeFile'   => '',
    ]
```
| _параметр_ | _тип_ | _значение_ |
|-|-|-|
| 'enabled' | `int` | Уведомитель включен для этих ошибок. Задаётся битовой маской ([см. константы ошибок](http://php.net/manual/ru/errorfunc.constants.php)).<br>**Выключить** уведомитель: `0`, или закомментировать. | 
| 'ignoreLogType' | `bool` | `true` - уведомитель не будет запущен для ошибок, которые предназначены для логирования ( [см. Логирование перехваченных исключений](https://github.com/peraleks/error-handler/wiki/Usage#%D0%9B%D0%BE%D0%B3%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BF%D0%B5%D1%80%D0%B5%D1%85%D0%B2%D0%B0%D1%87%D0%B5%D0%BD%D0%BD%D1%8B%D1%85-%D0%B8%D1%81%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B9)).<br> **Выключить**: `false`, или закомментировать.  |
| 'header' | `string` | Заголовок HTTP, который будет отправлен в клиенту.<br> **По умолчанию:** `HTTP/1.1 500 Internal Server Error`. |
| 'includeFile' | `string` | Полное имя файла, который выводит в браузер, страницу, уведомляющую пользователя о том, что на сервере произошла ошибка. .<br> **По умолчанию:** `View/serverError500.php`. |
***
![](https://cloud.githubusercontent.com/assets/19615952/24094637/a39a1a38-0d6a-11e7-9c84-bbe5ee6f9d93.png)
***
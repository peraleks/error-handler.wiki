Для тестирования в процессе разработки расширений (Notifiers) или просто для демонстрации работы **_ErrorHandler_**
можно воспользоваться файлом **/vendor/peraleks/error-handler/src/all_error.inc**.<br>
В файле присутствует код для генерации всех возможных ошибок и исключений PHP7, кроме **E_CORE_WARNING**.<br>
Скопируйте файл в удобное для вас место, например рядом с индексным файлом, и подключите.
```php
include __DIR__.'/all_error.inc';
```
В файле раскомментируйте строчку кода, генерирующую ошибку, которую вы хотите протестировать:
```php
/** [1]----------------  Error ------------------ exception_handler */
// undefined_function();
```
```php
/** [1]----------------  Error ------------------ exception_handler */
undefined_function();
```
## [[Configuration|Configuration]]
Выводит ошибки в консоль браузера.

```php
    \Peraleks\ErrorHandler\Notifiers\BrowserConsoleNotifier::class => [
        'enabled'        => E_ALL,
        'deferredView'   => true,
        'handleTrace'    => $trace,
//        'phpNativeTrace' => true,
        'console'        => 'log',
    ],
```
Добро пожаловать в wiki для работы с библиотекой RiVump

## Содержание
1. #### [Установка и настройка](#instructions)
2. #### [Мини-инструкции](#mini-instructions)
	- [Работа с composer-ом на хостинге Timeweb](#workwithcomposertimeweb)
	- [Работа с классами](#workwithclasses)
	- [Настройка PHPDebugbar](#debugbarsettings)
3. #### [Документация](#documentation)
	- [Ссылки на документацию к каждому пакету](#packagedoclinks)
4. #### [Пакеты](#packages)
	- [Встроенные пакеты](#reqpackages)
	- [Dev-пакеты](#devpackages)

<a name="instructions"></a> 

# [Установка и настройка](#instructions)

1. Скачайте и установите Composer глобально по [следующей ссылке](https://getcomposer.org/download/) (раздел *Windows Installer*)
2. Откройте терминал в необходимой вам папке и установите проект:
	- Если директория пуста:
		> composer create-project rivump/rivump .

	- Если директория имеет файлы:
		1. Выполните команду:
			> composer create-project rivump/rivump
		2. Скопируйте файлы с созданной папки **rivump** в свою изначальную директорию
	
	- Если у вас нет своего .gitingore выполните:
		> composer create-project --no-scripts rivump/rivump

	- Если	у вас есть уже .gitingore, добавьте в него следующие исключения:
		> /vendor/ <br />
		> composer.lock
3. Подключите kernel.php в своем проекте:
	> require "{КОРЕНЬ}/rivump/kernel.php"

	* Если вы на Битриксе добавляем следующий код в init.php:
		```php
		<?php
			$eventManager = EventManager::getInstance();
			$eventManager->addEventHandlerCompatible('main', 'onBeforeProlog', 'requireRivumpKernel');

			function requireRivumpKernel() {
				require_once($_SERVER['DOCUMENT_ROOT'].'/rivump/kernel.php');
			}
		?>
		```
4. [Настроить PHPDebugbar](#debugbarsettings)

<a name="mini-instructions"></a> 

# [Мини-инструкции](#mini-instructions)

<a name="workwithcomposertimeweb"></a> 

## Работа с composer-ом на хостинге Timeweb
- Необходимо перейти в SSH-консоль и выполнить команду:
	> /opt/php74/bin/php /usr/local/bin/composer {команда}

<a name="workwithclasses"></a> 

## Работа с классами
- Все классы находятся в папке `rivump/classes`
- Все новые классы должны находиться под нэймспейсом `RiVump`
- Создание и написание классов должно соответстововать стандарту `PSR-4`

<a name="debugbarsettings"></a>

## Настройка PHPDebugbar
- Если вы работаете на Битриксе:
	1. В `rivump\config\main.php` в поле `bitrix_users` добавить ID-пользователей для которых будет отображаться PHPDebugbar <br />
	(*Если массив оставить пустым, то PHPDebugbar будет отображаться у всех админов*)
	2. PHPDebugbar автоматически подключится для нужных пользователей

- Если вы работаете на другой платформе:
	1. Необходимо в теге `<head>` вызвать
		```php
		<?php
			RiVump\Facade\Debugbar::start();
		?>
		```
	2. В ***конце*** `<body>` вызвать
		```php
		<?php
			RiVump\Facade\Debugbar::render();
		?>
		```
- Есть метод быстрой инициализации (Без header и footer):
	```php
	<?php
		RiVump\Facade\Debugbar::fastInit();
	?>
	```	

## Добавление отдельных файлов в автолоад
1. Перейдите в `composer.json` и найдите поле `autoload`.
2. Добавьте в массив `files` путь к нужному файлу.
Пример:
```json
"autoload": {
	"psr-4": {
		/**/
	},
	"files": [
		"path/to/file.php"
	]
}
```
3. Выполнить в консоли команду:
	> composer dump-autoload -o

<a name="documentation"></a> 

# [Документация](#documentation)

<a name="packagedoclinks"></a> 

## Ссылки на документацию к каждому пакету:
- ### [Guzzle](https://docs.guzzlephp.org/en/stable/) - HTTP-клиент
- ### [Laravel Collections](https://docs.rularavel.com/docs/8.x/collections) - Работа с массива (коллекциями)
- ### [Flysystem](https://flysystem.thephpleague.com/v2/docs/usage/filesystem-api/) - Работа с файловой системой
- ### [Monolog](https://github.com/Seldaek/monolog) - Логирование по стандартам PSR
- ### [Symphony Cache](https://symfony.com/doc/current/components/cache.html) - Работа с кешэм по стандартам PSR
- ### [PHP Debugbar](http://phpdebugbar.com/docs/) - Удобный отладчик на клиенте
- ### [PHPUnit](https://phpunit.readthedocs.io/ru/latest/index.html) - Библиотека для Unit-тестирования
- ### [VarDumper](https://symfony.com/doc/current/components/var_dumper/introduction.html) - Удобный вывод данных в бразуер
- ### [Cron Scheduler](https://github.com/peppeocchi/php-cron-scheduler) - Планировщик задач PHP

<a name="packages"></a>

# [Пакеты](#packages)

<a name="reqpackages"></a>

## Встроенные пакеты
- <a href="https://packagist.org/packages/guzzlehttp/guzzle">guzzlehttp/guzzle</a>
- <a href="https://packagist.org/packages/illuminate/collections">illuminate/collections</a></li>
- <a href="https://packagist.org/packages/league/flysystem">league/flysystem</a>
- <a href="https://packagist.org/packages/monolog/monolog">monolog/monolog</a>
- <a href="https://packagist.org/packages/symfony/cache">symfony/cache</a>
- <a href="https://packagist.org/packages/phpunit/phpunit">phpunit/phpunit</a>
- <a href="https://packagist.org/packages/peppeocchi/php-cron-scheduler">peppeocchi/php-cron-scheduler</a>

<a name="devpackages"></a>

### Dev-пакеты
- <a href="https://packagist.org/packages/maximebf/debugbar">maximebf/debugbar</a>
- <a href="https://packagist.org/packages/symfony/var-dumper">symfony/var-dumper</a>

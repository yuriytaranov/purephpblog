# Pure PHP Blog

Блог на PHP без веб-фреймворка. На главной странице видны последние публикации каждой категории. Внутри категории можно сортировать посты по дате или числу просмотров, а на странице поста — перейти к материалам из тех же категорий.

В проекте есть собственный маршрутизатор, контейнер зависимостей и консольные команды. Для доступа к MySQL используется PDO, для HTML-шаблонов — Smarty. [Docker Compose](docker-compose.yml) запускает Nginx, PHP 8.5 FPM и MySQL 8.4.

## Архитектура

### Точки входа и зависимости

У приложения две точки входа. [`src/web/index.php`](src/web/index.php) обрабатывает HTTP-запросы, а [`src/cli.php`](src/cli.php) запускает консольные команды. Обе подключают [`bootstrap.php`](src/bootstrap.php) для автозагрузки классов и настраивают собственный экземпляр [`Container`](src/app/Container.php).

Метод `set()` регистрирует фабрику, а `get()` при первом обращении создаёт объект и сохраняет его для повторного использования. Так сервисы и репозитории в рамках одного запроса получают одно подключение к MySQL. Для контроллеров и команд метод `build()` читает типы параметров конструктора через Reflection и рекурсивно собирает зависимости.

### Как открывается страница поста

1. Nginx передаёт запрос `GET /post/{slug}` в `src/web/index.php`. [`Router`](src/app/Router.php) загружает классы маршрутов. [`WebRoute`](src/app/routes/WebRoute.php) связывает путь с методом [`IndexController::post()`](src/app/controllers/IndexController.php).
2. [`Route`](src/app/Route.php) извлекает `slug` из пути, создаёт контроллер через контейнер и передаёт `slug` в метод `post()`.
3. [`PostService`](src/app/services/PostService.php) запрашивает пост и данные изображения через [`PostRepository`](src/app/db/repository/PostRepository.php). Если пост найден, сервис увеличивает счётчик просмотров и запрашивает до трёх похожих публикаций.
4. Контроллер передаёт результат в [`HttpController::view()`](src/app/controllers/HttpController.php). В теме `blog` Smarty формирует HTML по [шаблону поста](src/app/themes/blog/home/post.tpl) или [шаблону ошибки](src/app/themes/blog/error.tpl), если публикация не найдена.
5. Точка входа вызывает [`Response::send()`](src/app/http/Response.php), чтобы отправить заголовки и вывести тело ответа.

### Данные и изображения

- **Посты и категории.** Один пост может входить в несколько категорий. При создании поста `PostRepository` записывает сам пост в `posts` и его связи с категориями в `post_category_rel` в одной транзакции.
- **Главная страница.** [`CategoryRepository::listWithPosts()`](src/app/db/repository/CategoryRepository.php) получает до трёх последних постов из каждой категории одним SQL-запросом. Оконная функция `ROW_NUMBER()` нумерует посты по дате внутри каждой категории. Внешний запрос оставляет первые три строки каждой группы.
- **Изображения.** [`FileService`](src/app/services/FileService.php) сохраняет файлы в `src/var/upload`, за пределами веб-каталога `src/web`. Метаданные хранятся в таблице `files`. По запросу `/file/{path}/{name}` [`FileController`](src/app/controllers/FileController.php) запрашивает у сервиса путь к файлу и его метаданные, затем отправляет файл клиенту.

### Консольные команды

[`CLIApp`](src/CLIApp.php) выбирает класс по имени команды и создаёт его через тот же механизм внедрения зависимостей, что и веб-приложение.

- [`migrate`](src/app/console/MigrateCommand.php) применяет [SQL-миграции](src/app/db/migrations) в порядке имён файлов и записывает их в таблицу `migrations`. При повторном запуске команда пропускает уже применённые миграции.
- [`seed`](src/app/console/SeedCommand.php) создаёт пять категорий и 60 постов с изображениями через те же сервисы, которые используют формы создания категорий и постов.

## Запуск

> В приложении нет проверки прав на создание постов и категорий. Используйте его локально или ограничьте доступ к `/manage/` на веб-сервере.

### Установка переменных окружения

```sh
cp example.env .env
```

### Сборка проекта

```sh
docker compose build
```

### Запуск контейнеров

```sh
docker compose up -d
```

### Установка зависимостей

```sh
docker compose exec app composer install
```

### Создание структуры БД

```sh
docker compose exec app php cli.php migrate
```

### Наполнение базы тестовыми данными

```sh
docker compose exec app php cli.php seed
```

После запуска откройте [http://localhost:8080](http://localhost:8080). Порт можно изменить в `.env` через `NGINX_PORT`.

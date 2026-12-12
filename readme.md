# LaravelTest

## Build and Run

```sh
$ cd LaravelTest
$ docker-compose build
```

```sh
$ docker-compose up -d
```

### Migration and Seeding

```sh
$ cp .env.example .env
$ docker-compose exec app bash
php artisan migrate
php artisan db:seed
```

## Container with Bash

```sh
$ docker-compose exec app bash
$ docker-compose exec db bash
```

## Access

```
http://localhost:8080
```

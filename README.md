# laravel-basic-auth

Site-wide HTTP basic auth for Laravel and Statamic apps, switched on per environment with env vars. Intended for staging, demo and soft-launch sites.

- Laravel 8–13, PHP 8.2+
- No code changes in the app: install it and set env vars
- Protects the `web` middleware group and Statamic's control panel (`statamic.cp`)
- Leaves Laravel's `/up` health check open (it sits outside both groups)
- Timing-safe credential check; fails open if enabled without credentials
- Sends `X-Robots-Tag: noindex, nofollow` while enabled (toggle with `BASIC_AUTH_NOINDEX`)

## Install

Add the repository to the app's `composer.json`:

```json
"repositories": [
    {
        "type": "vcs",
        "url": "https://github.com/ember-technology-ltd/laravel-basic-auth"
    }
]
```

Then:

```bash
composer require ember-technology-ltd/laravel-basic-auth
```

The service provider is auto-discovered.

## Configure

| Env var | Default | |
|---|---|---|
| `BASIC_AUTH_ENABLED` | `false` | Turn auth on |
| `BASIC_AUTH_USERNAME` | | |
| `BASIC_AUTH_PASSWORD` | | Inject from Secrets Manager/SSM in ECS |
| `BASIC_AUTH_REALM` | `Restricted` | Shown in some browsers' login prompt |
| `BASIC_AUTH_NOINDEX` | `true` | Send `X-Robots-Tag: noindex, nofollow` while auth is enabled |

If `BASIC_AUTH_ENABLED=true` but the username or password is empty, the site stays open rather than locking everyone out.

### Noindex

While `BASIC_AUTH_ENABLED=true`, every response from the protected groups carries `X-Robots-Tag: noindex, nofollow`. That includes the 401 challenge, `except` paths, and the fail-open case (enabled but credentials missing). It overrides any `X-Robots-Tag` the app sets (e.g. via SEO Pro). Set `BASIC_AUTH_NOINDEX=false` to turn it off, e.g. for a soft-launch site you want indexed. It never applies when basic auth is disabled, so production is unaffected. Routes outside the groups (`/up`, `api.php`, Glide) don't get the header.

Keep it disabled in `phpunit.xml`:

```xml
<env name="BASIC_AUTH_ENABLED" value="false" force="true"/>
```

### Excluding paths or adding groups

Publish the config:

```bash
php artisan vendor:publish --tag=basic-auth-config
```

- `except`: path patterns that skip auth, e.g. `['webhooks/*']`
- `middleware_groups`: groups to protect (default `['web', 'statamic.cp']`; missing groups are ignored)

The middleware is also available as the `basic-auth` alias for individual routes.

## Caveats

- **Routes outside the groups are not protected**, e.g. `/up`, `routes/api.php`, Statamic's REST/GraphQL API and Glide image routes.
- **Statamic full static caching** (`file` driver served directly by nginx) bypasses PHP, so cached pages skip auth. Half-measure static caching is fine.
- **CDNs**: check that an unauthenticated request returns 401 rather than a cached page. CloudFront includes `Authorization` in the cache key when it forwards it; the 401 response is sent with `Cache-Control: no-store`.

## Health checks

Point ALB and ECS health checks at a route outside the protected groups, or they will get a 401 once auth is enabled. Laravel 11+ has `/up` (`health: '/up'` in `bootstrap/app.php`). Laravel 8–10 apps need to add one in `app/Providers/RouteServiceProvider.php`, outside any middleware group (not in `routes/web.php`):

```php
$this->routes(function () {
    Route::get('/up', fn () => response('OK', 200, ['Cache-Control' => 'no-store']));

    // existing api and web groups...
});
```

Deploy the route and switch the health checks to `/up` before setting `BASIC_AUTH_ENABLED=true`.

## Migrating an app with its own `EnforceBasicAuth`

1. Remove the app's middleware class, its registration (`bootstrap/app.php` or `app/Http/Kernel.php`) and its tests.
2. Keep or delete `config/basic_auth.php`. The package uses the same config key and env vars, so an existing published file keeps working (add `middleware_groups` and `except` to it if you need them).

## Development

```bash
composer install
vendor/bin/phpunit
```

CI runs the suite against every supported Laravel major.

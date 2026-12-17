# Autenticación con Laravel · EjemploSeg

Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

Aplicación de registro e inicio de sesión con panel autenticado.

## Equipo de trabajo

- [Bryan Grogan](https://github.com/BryanGrogan24)

## Capturas / Demo

![Autenticación con Laravel · EjemploSeg · vista principal](docs/screenshots/main.png)

**Demostración propuesta.** Crear una cuenta de prueba, cerrar sesión e intentar abrir el panel sin autenticación. Debe solicitar el inicio de sesión.

## Funcionalidad

- [x] Configurar Fortify para gestionar la autenticación. [Commit 950e104](https://github.com/BryanGrogan24/EjemploSeg/commit/950e104c3f799639692f68b0d382b7b73a7c57f5)
- [x] Vincular las vistas Blade al panel protegido. [Commit 26eae39](https://github.com/BryanGrogan24/EjemploSeg/commit/26eae397ae80dd51257b5f5ddd9addd0d8857270)
- [x] Unificar los formularios de acceso y registro. [Commit 0cfd6ed](https://github.com/BryanGrogan24/EjemploSeg/commit/0cfd6ed6c5f56d0725bcf66facde6841ad472123)

## Tecnologías

`Laravel 13` | `PHP` | `Fortify` | `Blade` | `Composer` | `Vite`

## Ejecución

Con Git instalado y acceso al repositorio, partir de un directorio nuevo.

```bash
git clone https://github.com/BryanGrogan24/EjemploSeg.git proyecto
cd proyecto
```

Instalar PHP compatible con `composer.json`, Composer, Node.js y npm. Habilitar PDO SQLite y usar una base local vacía. En PowerShell, sobre un clon nuevo:
```bash
composer install
Copy-Item .env.example .env
php artisan key:generate
New-Item database/database.sqlite -ItemType File -ErrorAction SilentlyContinue
php artisan migrate
npm install
npm run build
php artisan serve
```
Comprobar que `DB_CONNECTION=sqlite` antes de migrar. Abrir la dirección que indique Artisan.

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 3 |
| Issues / PRs fusionados | 0 / 0 |
| Cobertura de pruebas | Sin porcentaje verificado |
| Última actualización | 2026-10-01 |

Corte del 17 de diciembre de 2026 sobre [`main` · 0cfd6ed](https://github.com/BryanGrogan24/EjemploSeg/commit/0cfd6ed6c5f56d0725bcf66facde6841ad472123). El recuento incluye los commits alcanzables desde esa revisión, incluidos los del equipo. Las incidencias y los PR corresponden al repositorio completo.

## Reflexión y Aprendizajes

**Habilidad y conceptos aplicados.** Fortify separa las acciones de autenticación de las vistas Blade. Ocultar el enlace de acceso al panel no protege la ruta: el control de sesión debe aplicarse en el servidor.

**Qué funcionó bien.** La plantilla compartida conserva la misma estructura en el inicio de sesión y el registro.

**Qué se podría mejorar.** Añadir pruebas HTTP de acceso anónimo, correo duplicado y credenciales inválidas.


---

## Referencia del framework Laravel

<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

In addition, [Laracasts](https://laracasts.com) contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

You can also watch bite-sized lessons with real-world projects on [Laravel Learn](https://laravel.com/learn), where you will be guided through building a Laravel application from scratch while learning PHP fundamentals.

## Agentic Development

Laravel's predictable structure and conventions make it ideal for AI coding agents like Claude Code, Cursor, and GitHub Copilot. Install [Laravel Boost](https://laravel.com/docs/ai) to supercharge your AI workflow:

```bash
composer require laravel/boost --dev

php artisan boost:install
```

Boost provides your agent 15+ tools and skills that help agents build Laravel applications while following best practices.

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

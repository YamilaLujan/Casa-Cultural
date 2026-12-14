# Casa Cultural — Sistema de Inscripciones a Talleres

**Estudiante:** Yamila  
**Proyecto:** Sistema de Inscripciones a Talleres  
**Framework:** Laravel  
**Lenguaje:** PHP  
**Base de datos:** MySQL

## Descripción

Aplicación web para un centro cultural que permite consultar talleres, conocer a sus docentes, realizar inscripciones y administrar los talleres y sus participantes.

El proyecto incluye una API REST pública y pruebas automatizadas.

## Tecnologías

- PHP
- Laravel
- MySQL
- Blade
- HTML
- CSS
- Thunder Client
- PHPUnit

## Instalación

1. Clonar el repositorio.
2. Ejecutar `composer install`.
3. Copiar `.env.example` como `.env`.
4. Crear la base de datos `centro_cultural`.
5. Configurar las credenciales de MySQL en `.env`.
6. Ejecutar `php artisan key:generate`.
7. Ejecutar `php artisan migrate:fresh --seed`.
8. Ejecutar `php artisan serve`.

## Pruebas

Ejecutar:

`php artisan test`

## Rutas web

| Método | URL | Controlador |
|---|---|---|
| GET | / | PaginaController@inicio |
| GET | /talleres-publicos | PaginaController@talleres |
| GET | /talleres-publicos/{taller} | PaginaController@detalle |
| GET | /contacto | PaginaController@contacto |
| GET | /talleres | TallerController@index |
| GET | /talleres/create | TallerController@create |
| POST | /talleres | TallerController@store |
| GET | /talleres/{taller}/edit | TallerController@edit |
| PUT | /talleres/{taller} | TallerController@update |
| DELETE | /talleres/{taller} | TallerController@destroy |

## API REST

| Método | Endpoint | Respuestas |
|---|---|---|
| GET | /api/talleres | 200 |
| GET | /api/talleres/{taller} | 200, 404 |
| POST | /api/talleres | 201, 422 |
| PUT | /api/talleres/{taller} | 200, 404, 422 |
| DELETE | /api/talleres/{taller} | 204, 404, 409 |
| POST | /api/talleres/{taller}/inscripciones | 201, 404, 422 |

### Ejemplo de consulta

GET `/api/talleres`

Respuesta: lista de talleres con sus docentes.

### Ejemplo de creación

POST `/api/talleres`

Enviar un JSON con docente_id, nombre, descripción, categoría, día, horario, duración, cupo, precio y fecha de inicio.

Respuesta correcta: 201 Created.

### Ejemplo de error

POST `/api/talleres` con datos inválidos.

Respuesta: 422 Unprocessable Content.

Todos los requests deben enviar `Accept: application/json`.

## Diagrama entidad-relación

[Diagrama entidad-relación](docs/der.png)

## Capturas

Las capturas de la aplicación se encuentran en `docs/capturas/`.

## Colección API

La colección de Thunder Client se encuentra en `docs/api/Casa-Cultural-API.json`.

## Documentación

La especificación de requisitos se encuentra en `docs/SRS.md`.

# DevWebCamp — Conferencia de Desarrollo Web

Aplicación web para una conferencia de desarrollo web (DevWebCamp) construida
con PHP y un framework MVC propio, sin framework externo: router, ORM ligero
tipo Active Record sobre MySQL y vistas PHP.

Incluye el sitio público del evento (ponentes, conferencias, workshops,
paquetes y mapa), registro de usuarios con confirmación por email, compra de
pases con PayPal, selección de conferencias/workshops con control de plazas,
boleto virtual y panel de administración.

## Características

### Sitio público
- Página de inicio con resumen del evento (totales de ponentes, conferencias y
  workshops), slider de ponentes (Swiper) y mapa con Leaflet/OpenStreetMap.
- Agenda de conferencias y workshops agrupada por día (viernes/sábado) y tipo.
- Página informativa del evento y página de paquetes.
- Animaciones al hacer scroll con AOS y estilos con Sass/BEM.

### Cuentas de usuario
- Registro con confirmación de cuenta por email (token + PHPMailer).
- Login con sesiones PHP y contraseñas con `password_hash`/`password_verify`;
  los administradores son redirigidos al panel.
- Recuperación de contraseña por email con token de restablecimiento.

### Registro al evento y pagos
- Tres pases: **Free Pass** ($0, acceso virtual), **Presential Pass** ($199) y
  **Virtual Pass** ($49).
- Pago de los pases de pago con los botones de **PayPal** (SDK de JavaScript de
  PayPal en la vista de registro); al capturarse la orden se guarda el registro
  con el id de pago (`pago_id`) en el endpoint `/finalizar-registro/pagar`.
- El pase presencial permite elegir conferencias y workshops y un regalo,
  descontando las plazas disponibles (`disponibles`) de cada evento, con
  confirmación mediante SweetAlert2.
- Boleto virtual accesible con un token de 8 caracteres (`/boleto?id=…`).

### Panel de administración
- Dashboard con últimos registros, ingresos estimados según pases vendidos y
  eventos con más/menos plazas disponibles.
- CRUD de ponentes con paginación, etiquetas (tags), redes sociales y foto
  procesada con Intervention Image (versiones PNG y WebP de 800×800 en
  `public/img/speakers/`).
- CRUD de eventos (conferencias/workshops) con categoría, día, hora, ponente y
  plazas, con paginación.
- Listado paginado de registrados y conteo de regalos elegidos (vía API JSON).
- Endpoints JSON internos para horarios de eventos, ponentes y regalos,
  consumidos con `fetch` desde el JavaScript del cliente.

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | PHP 8, MVC propio (`Router.php`, controladores y vistas PHP) |
| Base de datos | MySQL/MariaDB vía `mysqli`, modelos Active Record propios |
| Dependencias PHP | PHPMailer ^6.5, vlucas/phpdotenv ^5.4, Intervention Image ^3.9 (driver GD) |
| Frontend | JavaScript vanilla (módulos), Sass con metodología BEM |
| Librerías JS | Swiper 11, SweetAlert2 11, @paypal/paypal-js 8; Leaflet y AOS por CDN |
| Pagos | PayPal JavaScript SDK (botones y captura de orden en el cliente) |
| Build | Gulp 4 (Sass, Webpack vía webpack-stream, Terser, imágenes WebP/AVIF) |

## Arquitectura y estructura

Patrón MVC clásico con front controller en `public/index.php`, donde se
registran todas las rutas. Los modelos extienden una clase `ActiveRecord` que
centraliza el acceso a MySQL (`all`, `find`, `where`, `paginar`, `guardar`, …).

```
├── Router.php                  # Router propio: get/post, render de vistas
├── classes/
│   ├── Email.php               # Correos de confirmación y restablecimiento
│   └── Paginacion.php          # Paginación para los listados del admin
├── controllers/
│   ├── PaginasController.php   # Inicio, evento, paquetes, conferencias, 404
│   ├── AuthController.php      # Login, registro, confirmación, recuperar clave
│   ├── RegistroController.php  # Pases, pago PayPal, selección y boleto
│   ├── DashboardController.php # Panel: ingresos y disponibilidad
│   ├── PonentesController.php  # CRUD de ponentes (admin)
│   ├── EventosController.php   # CRUD de eventos (admin)
│   ├── RegistradosController.php / RegalosController.php
│   └── APIEventos.php / APIPonentes.php / APIRegalos.php   # JSON
├── models/                     # ActiveRecord + Usuario, Ponente, Evento,
│                               # Categoria, Dia, Hora, Paquete, Regalo,
│                               # Registro, EventosRegistros, EventoHorario
├── includes/
│   ├── app.php                 # Autoload, Dotenv y conexión
│   ├── database.php            # Conexión mysqli desde variables de entorno
│   └── funciones.php           # is_auth(), is_admin(), helpers
├── views/                      # paginas/, auth/, registro/, admin/, templates/
├── src/
│   ├── js/                     # app, slider, mapa, registro, ponentes, horas, tags
│   ├── scss/                   # base, ui, paginas, admin, registro (BEM)
│   └── img/
├── public/
│   ├── index.php               # Front controller y definición de rutas
│   ├── build/                  # CSS/JS/imágenes compilados por Gulp
│   └── img/speakers/           # Fotos de ponentes (PNG + WebP)
├── gulpfile.js
└── composer.json · package.json
```

### Modelo de datos (tablas MySQL)

- `usuarios` — nombre, apellido, email, password, confirmado, token, admin.
- `ponentes` — nombre, apellido, ciudad, país, imagen, tags, redes.
- `eventos` — nombre, descripción, disponibles, categoria_id, dia_id, hora_id,
  ponente_id. Con tablas de apoyo `categorias`, `dias` y `horas`.
- `paquetes`, `regalos` — catálogos de pases y regalos.
- `registros` — paquete_id, pago_id, token, usuario_id, regalo_id.
- `eventos_registros` — relación entre registro y eventos elegidos.

> El repositorio no incluye dump SQL ni migraciones: el esquema debe crearse a
> partir de los modelos anteriores, junto con los datos semilla de categorías,
> días, horas, paquetes y regalos.

## Requisitos

- PHP 8.x con extensiones `mysqli` y `gd` (para Intervention Image).
- Composer.
- MySQL o MariaDB.
- Node.js y npm (solo para recompilar assets con Gulp; el repo ya incluye
  `public/build/`).
- Cuenta SMTP para los correos de confirmación/restablecimiento y una cuenta
  de PayPal (sandbox o producción) para los pagos.

## Instalación y ejecución local

```bash
git clone https://github.com/DarkfireLycaon/DebWebCamp.git
cd DebWebCamp

composer install
npm install
```

Crea la base de datos MySQL y el esquema según los modelos (ver arriba), y
configura las variables de entorno en **`includes/.env`** — ojo: Dotenv se
carga desde la carpeta `includes/`, no desde la raíz, y ese archivo está en
`.gitignore`. No hay `.env.example` en el repo; crea el archivo con los nombres
de la sección siguiente.

Sirve la aplicación con el document root en `public/`. Con el servidor
integrado de PHP, usando `public/index.php` como router:

```bash
php -S localhost:8000 -t public public/index.php
```

En producción se recomienda Apache/Nginx con el document root apuntando a
`public/`.

Para recompilar y vigilar los assets (Sass, JS e imágenes) durante el
desarrollo:

```bash
npm run dev        # equivale a: gulp dev
```

Tareas individuales disponibles: `npx gulp css`, `npx gulp js`,
`npx gulp imagenes`, `npx gulp versionWebp`, `npx gulp versionAvif`.

## Variables de entorno

Se leen desde `includes/.env` (solo nombres):

- **Base de datos:** `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`
- **Correo SMTP:** `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS`
- **URL base** (enlaces en los correos): `HOST`

Además, el `client-id` del SDK de PayPal está escrito directamente en la vista
`views/registro/crear.php`: sustitúyelo por el de tu propia cuenta (sandbox
para pruebas) antes de desplegar; lo ideal es moverlo a una variable de
entorno.

## Rutas principales

Definidas en `public/index.php`.

### Públicas
| Método | Ruta | Descripción |
|---|---|---|
| GET | `/` | Inicio (resumen, ponentes, agenda, mapa) |
| GET | `/devwebcamp` | Sobre el evento |
| GET | `/paquetes` | Paquetes/pases |
| GET | `/workshop-conferencias` | Agenda de conferencias y workshops |
| GET | `/404` | Página de error |

### Autenticación
| Método | Ruta | Descripción |
|---|---|---|
| GET/POST | `/registro` | Crear cuenta (envía email de confirmación) |
| GET | `/confirmar-cuenta?token=…` | Confirmar cuenta |
| GET | `/mensaje` | Aviso tras el registro |
| GET/POST | `/login` | Iniciar sesión |
| POST | `/logout` | Cerrar sesión |
| GET/POST | `/olvide` | Solicitar restablecimiento de contraseña |
| GET/POST | `/reestablecer?token=…` | Definir nueva contraseña |

### Registro al evento (requiere sesión)
| Método | Ruta | Descripción |
|---|---|---|
| GET | `/finalizar-registro` | Elegir pase (Free / Presential / Virtual) |
| POST | `/finalizar-registro/gratis` | Registrar pase gratuito |
| POST | `/finalizar-registro/pagar` | Guardar registro tras pago PayPal (`paquete_id`, `pago_id`) |
| GET/POST | `/finalizar-registro/conferencias` | Elegir conferencias/workshops y regalo (pase presencial) |
| GET | `/boleto?id=…` | Boleto virtual |

### Administración (requiere usuario admin)
| Método | Ruta | Descripción |
|---|---|---|
| GET | `/admin/dashboard` | Panel con ingresos y disponibilidad |
| GET | `/admin/ponentes` (+ `/crear`, `/editar`, POST `/eliminar`) | CRUD de ponentes |
| GET | `/admin/eventos` (+ `/crear`, `/editar`, POST `/eliminar`) | CRUD de eventos |
| GET | `/admin/registrados` | Registrados (paginado) |
| GET | `/admin/regalos` | Regalos elegidos |

### API JSON interna
| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/eventos-horario?dia_id=…&categoria_id=…` | Eventos por día y categoría |
| GET | `/api/ponentes` | Todos los ponentes |
| GET | `/api/ponente?id=…` | Un ponente |
| GET | `/api/regalos` | Regalos con conteo (solo admin) |

## Créditos

Proyecto desarrollado por Rafael Torretta como proyecto final del curso
*Desarrollo Web Completo* de Juan Pablo De la Torre Valdez
([codigoconjuan.com](https://codigoconjuan.com)), como consta en el
`composer.json` del repositorio.

## Autor

**Rafael Torretta** — Full Stack Developer

- Portafolio: https://torretta-portfolio.netlify.app/
- LinkedIn: https://www.linkedin.com/in/rafael-torretta/
- GitHub: https://github.com/DarkfireLycaon

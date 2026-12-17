# Ferretería Los Maestros — Frontend React (Examen Final DSY1104)

Este proyecto es la tienda web de **Ferretería Los Maestros**. Se inició en HTML, CSS y JavaScript (EP1), se migró a **React + Vite** (EP2) y después se integró con Spring Boot (EP3). Para el Examen Final se conservó la interfaz y se dividió el backend de negocio en **Productos** y **Ventas**, manteniendo **Auth** por separado.

> Este README describe la versión del Examen Final probada localmente el **17 de diciembre de 2026**, no la versión antigua de EP2.

## 1. Arquitectura actual

| Componente | Puerto local | Responsabilidad | Base de datos |
|---|---:|---|---|
| React + Vite | 5173 | Vistas, navegación, estados, formularios y carrito | No usa base de datos propia |
| Auth — Spring Boot | 8081 | Registro, login, usuarios, roles y emisión/renovación de JWT | `ferreteria_auth` |
| Productos — Spring Boot | 8080 | Catálogo, categorías, CRUD e inventario | `ferreteria_los_maestros` |
| Ventas — Spring Boot | 8082 | Compras, boletas, detalles y anulación | `ferreteria_ventas` |

**Flujo de compra:** React → Ventas (8082) → API REST interna de Productos (8080) para reservar stock → Ventas guarda boleta y detalle. La reserva en Productos y el registro de Ventas son transacciones locales distintas; la lógica de compensación no sustituye una transacción distribuida completa.

El frontend utiliza los siguientes servicios:

- `src/services/authService.js` → Auth.
- `src/services/productosService.js` → Productos.
- `src/services/boletasService.js` → Ventas.
- `src/services/api.js` → solicitudes HTTP, JWT y tratamiento de errores.

## 2. Configuración y puesta en marcha (Windows)

1. Inicia **MySQL/MariaDB** y prepara las tres bases con `infraestructura/crear_bases_tres_servicios.sql`, incluido en el ZIP completo. Si ya existían, **no las borres** y respalda sus datos antes de ejecutar los backends.
2. Abre tres terminales en las respectivas carpetas `ferreteria-los-maestros-auth`, `ferreteria-los-maestros-productos` y `ferreteria-los-maestros-ventas`:

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

3. Desde la carpeta `ferreteria-los-maestros-frontend` ejecuta:

   ```powershell
   npm ci
   npm run dev
   ```

4. Visita `http://localhost:5173`.

`.env.development` ya define las direcciones de los tres servicios:

```dotenv
VITE_AUTH_API_URL=http://localhost:8081/api/v1
VITE_API_URL=http://localhost:8080/api/v1
VITE_VENTAS_API_URL=http://localhost:8082/api/v1
```

Si cambias esos valores, reinicia Vite. Las rutas de Swagger son:

- Auth: `http://localhost:8081/swagger-ui/index.html`
- Productos: `http://localhost:8080/swagger-ui/index.html`
- Ventas: `http://localhost:8082/swagger-ui/index.html`

**Nota de compatibilidad:** en la prueba local con MariaDB, el microservicio **Productos** necesitó `org.hibernate.dialect.MariaDBDialect` para ejecutar correctamente la reserva de stock. Esta corrección ya está incorporada al ZIP corregido. No confundas el cambio con una modificación del frontend.

## 3. Vistas y funciones existentes

| Zona | Funcionalidad |
|---|---|
| Tienda pública | Inicio, catálogo, categorías, ofertas, búsqueda, filtros y detalle de producto |
| Cliente | Registro/login, Mi cuenta, carrito, checkout, retiro/despacho y confirmación |
| Vendedor | Panel de trabajo, inventario, boletas y consulta de detalles |
| Administrador | Panel administrativo y operaciones de crear, consultar, actualizar y eliminar productos; inventario y boletas |

Rutas principales: `/`, `/catalogo`, `/categorias`, `/ofertas`, `/producto/:codigo`, `/carrito`, `/login`, `/registro`, `/mi-cuenta`, `/checkout`, `/compra-exitosa`, `/pago-error`, `/vendedor`, `/inventario`, `/boletas` y `/admin`.

Los productos **no se guardan mediante un CRUD simulado en localStorage**: las operaciones administrativas usan `GET`, `POST`, `PUT` y `DELETE` de la API de Productos y se persisten en MariaDB. El carrito se gestiona en React con Context y localStorage. La sesión utiliza **sessionStorage** (`token`, `usuario`) y se recupera al recargar la página; se elimina al cerrar sesión o la pestaña. No se mantiene un modo de sesión local alternativo por “Recuérdame”.

La API de Ventas calcula los importes efectivos y coordina el descuento de stock; el precio calculado por el navegador no es la fuente de verdad.

## 4. Seguridad

Auth autentica al usuario y entrega JWT. React añade `Authorization: Bearer <token>` cuando corresponde. Las rutas de React mejoran la navegación por rol, mientras que **Spring Security** determina los permisos de las operaciones del servidor.

- Invitado: puede consultar el catálogo y usar el carrito según las rutas públicas.
- `CLIENTE`: accede a Mi cuenta y a sus compras.
- `VENDEDOR`: revisa inventario y boletas, sin gestión administrativa del catálogo.
- `ADMINISTRADOR`: puede administrar productos y acceder a operaciones autorizadas.

Se comprobó que las peticiones sin token a `GET /api/v1/boletas` y `GET /api/v1/usuarios` responden **401**. Una petición a usuarios con JWT del vendedor responde **403**. También se verificó la redirección React de `/admin` a `/vendedor` para ese rol.

Los usuarios de demostración se crean en el microservicio Auth. Sus contraseñas predeterminadas son **solo de desarrollo**; si un usuario ya existía, el arranque no reemplaza su contraseña.

## 5. Pruebas automatizadas y cobertura verificadas

El **17 de diciembre de 2026** se ejecutaron localmente estas pruebas:

| Proyecto | Ejecutor | Pruebas aprobadas | Fallidas |
|---|---|---:|---:|
| React | Vitest + React Testing Library | 40 de 40 (22 archivos) | 0 |
| Auth | JUnit / Maven | 12 de 12 | 0 |
| Productos | JUnit / Maven | 3 de 3 | 0 |
| Ventas | JUnit / Maven | 3 de 3 | 0 |
| **Total** | | **58 de 58** | **0** |

La cobertura global **de React solamente**, medida con `npm run coverage` y V8, fue:

| Sentencias | Ramas | Funciones | Líneas |
|---:|---:|---:|---:|
| 88,68 % | 73,41 % | 78,57 % | 88,68 % |

**58/58 pruebas aprobadas no significa 100 % de cobertura.** La cobertura Java no fue medida con JaCoCo. Los resultados están documentados en `Documento_Cobertura_Testing_EFT_Ferreteria_Los_Maestros.docx`, incluido entre los documentos académicos, **no dentro de esta carpeta de código**.

Comandos desde la carpeta del frontend:

```powershell
npm run test
npm run coverage
npm run build
```

Desde cada carpeta Java:

```powershell
.\mvnw.cmd test
```

Las advertencias de React Router relativas a su versión 7 y de Mockito sobre carga dinámica de agentes no provocaron fallos de test.

## 6. Pruebas funcionales realizadas

- Se pudo iniciar sesión como cliente, vendedor y administrador.
- Se comprobó el catálogo con 10 productos y las pantallas de sus roles.
- Se registró una compra de **5 sacos de cemento MC001** por **$29.950** (boleta `LM-E7CBF250`).
- Se comprobó en MySQL la boleta, el detalle de 5 unidades y la disminución de stock de **80 a 75**.
- Se probó crear, editar y eliminar el producto temporal `TEST001` desde el administrador.
- Se comprobaron restricciones 401, 403 y de navegación por roles.

Estas evidencias no significan que se hayan probado todas las rutas o escenarios de error; la anulación con restitución de stock, los cortes de red y el despliegue público permanecen pendientes de verificación específica.

## 7. Producción y puntos pendientes

El archivo `.env.production` utiliza las siguientes rutas relativas, previstas para un proxy como el archivo `infraestructura/nginx-tres-servicios.conf` del ZIP completo:

```dotenv
VITE_AUTH_API_URL=/api/auth-service/v1
VITE_API_URL=/api/productos-service/v1
VITE_VENTAS_API_URL=/api/ventas-service/v1
```

**No hay evidencia en esta revisión de un despliegue funcional en AWS o Docker.** La configuración de Nginx es una propuesta de despliegue que debe verificarse si se utiliza. La Forma E contiene además requisitos como mapa interactivo y operaciones completas de cuenta corriente, cuyo cumplimiento debe revisarse por separado.

## 8. Documentación académica

Para evitar información contradictoria se retiraron del frontend del examen los informes e instrucciones históricas de EP2. Los documentos actualizados se entregan **fuera del código**, en el ZIP de documentación:

- `ERS_Ferreteria_Los_Maestros_EFT_V3.docx`
- `Manual_Usuario_EFT_Ferreteria_Los_Maestros.docx`
- `Documento_Cobertura_Testing_EFT_Ferreteria_Los_Maestros.docx`
- `Documentacion_APIs_EFT_Ferreteria_Los_Maestros.docx`
- `Documento_APIs_e_Integracion_EFT_Ferreteria_Los_Maestros.docx`

No se modificaron los componentes React ni sus pruebas para esta limpieza documental.

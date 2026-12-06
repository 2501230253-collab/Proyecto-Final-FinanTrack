# FinanTrack — Proyecto Final

Aplicación de finanzas personales: registra **ingresos**, **gastos** y un **presupuesto mensual**, y consulta un **dashboard** y **reportes**.

* **Backend**: Python · Django · Django REST Framework · JWT (SimpleJWT) · CORS · SQLite
* **Frontend**: HTML5 · CSS3 (variables, Flexbox y Grid) · JavaScript ES6 modular · Vite

## Pantallas de esta entrega
- **Acceso**: iniciar sesión / crear cuenta, cierre de sesión y manejo de sesión vencida (401).
- **Dashboard**: dinero disponible, ingresos y gastos del mes, presupuesto y últimos movimientos.
- **Presupuesto mensual**: límite de gasto de cada mes con barra de progreso.
- **Ingresos** y **Gastos**: filtros, alta, edición y eliminación; botón *Generar pagos fijos*.
- **Reportes**: resumen mensual, gastos por categoría y comparativo de 6 meses.

## Cómo ejecutarlo

Requisitos: **Python 3.12 o superior** y **Node.js 20.19 o superior** (o 22.12+).

Se usan **dos terminales** (una para cada servidor), las dos encendidas al mismo tiempo.

### Terminal 1 — Backend (Django)
```bash
cd finantrack-backend
python -m venv venv
.\venv\Scripts\Activate        # Windows  (macOS/Linux: source venv/bin/activate)
pip install -r requirements.txt
python manage.py runserver
```
Queda en http://127.0.0.1:8000/ . La base de datos `db.sqlite3` ya incluye las tablas y datos de prueba.

### Terminal 2 — Frontend (Vite)
```bash
cd finantrack-frontend
npm install
npm run dev
```
Abre http://localhost:5173/

## Usuarios de prueba
| Para qué | Usuario | Contraseña |
|---|---|---|
| Entrar a la aplicación | `demo` | `Demo12345` |
| Panel de administración (`/admin/`) | `admin` | `Admin12345` |

También puedes crear tu propia cuenta desde la pantalla de acceso. Para regenerar los datos de demostración (tomando como referencia el mes actual): `python manage.py cargar_datos_demo`.

## Endpoints de la API
| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/registro/` | Crear cuenta (público) |
| POST | `/api/token/` · `/api/token/refresh/` | Iniciar sesión / renovar token (JWT) |
| GET | `/api/perfil/` | Datos del usuario con sesión iniciada |
| GET | `/api/dashboard/?anio=&mes=` | Dinero disponible, ingresos/gastos del mes, presupuesto, últimos movimientos |
| GET | `/api/reportes/mensual/?anio=&mes=` | Resumen mensual con desglose y comparativo de 6 meses |
| GET · POST | `/api/gastos/` `/api/ingresos/` `/api/presupuestos/` `/api/categorias/` `/api/etiquetas/` | Listar y crear |
| GET · PUT · PATCH · DELETE | `/api/<recurso>/<id>/` | Ver, editar y eliminar un registro |
| POST | `/api/gastos/generar-fijos/` | Copia los pagos fijos del mes anterior (transacción) |

**Filtros** (listados de gastos e ingresos): `?search=` `&categoria=` `&tipo=` `&mes=` `&anio=` `&monto_min=` `&monto_max=` `&fecha_desde=` `&fecha_hasta=` y, solo en gastos, `&etiqueta=`.

**Reglas de negocio**: monto mayor a cero; categorías y etiquetas solo del propio usuario (y del tipo correcto); un solo presupuesto por mes; categorías/etiquetas sin nombres repetidos; aviso al superar el presupuesto del mes; los pagos fijos generados no se duplican.

## Estructura
```
finantrack-backend/
  config/            configuración (settings, urls)
  finanzas/          app: models, serializers, views, urls, admin, filtros
  db.sqlite3         base de datos SQLite
finantrack-frontend/
  src/api/           comunicación HTTP: http.js, auth.js, recursos.js, session.js
  src/ui/            pantallas y componentes
  src/main.js        arranque y navegación
  src/style.css      estilos (variables :root, Flexbox, Grid)
```


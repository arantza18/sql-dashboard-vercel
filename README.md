# Data Quality Dashboard (Vercel + Python + PostgreSQL)

Dashboard web que muestra métricas clave de calidad del dato *en tiempo real* mediante **consultas SQL** a una base de datos (PostgreSQL).
El back-end está construido como **funciones serverless en Python** para Vercel; el front-end es estático con **Chart.js**.

## Arquitectura
- **Vercel Static Hosting** sirve `index.html`.
- **Vercel Python Functions** en `api/index.py` exponen endpoints:
  - `GET /api/tables` — Lista tablas detectadas.
  - `GET /api/summary?table=schema.table` — Nulos por columna, cardinalidad, tipos, filas totales y duplicadas (por combinación de todas las columnas), y estadísticas numéricas.
  - `GET /api/histogram?table=schema.table&column=col&buckets=20` — Histograma para una columna numérica.
  - `GET /api/preview?table=schema.table&limit=10` — Muestra previa de filas.
- **PostgreSQL** externo (recomendado: Neon, Supabase, RDS, etc.).

## Variables de entorno
Configure en Vercel (Project Settings → Environment Variables):
- `DATABASE_URL`: cadena de conexión PostgreSQL, p. ej.
  `postgresql://USER:PASS@HOST:PORT/DBNAME`

## Despliegue en Vercel
1) Instale la CLI y ejecute localmente:
```bash
npm i -g vercel
vercel dev
```
2) Conecte su repositorio (GitHub/GitLab/Bitbucket) a Vercel o ejecute:
```bash
vercel
```
3) Establezca `DATABASE_URL` en el panel del proyecto y redeploy.

> Nota: Este proyecto usa el runtime Python de Vercel con `BaseHTTPRequestHandler`.
> Los endpoints se auto-escalan y no mantienen estado entre invocaciones.

## Desarrollo local con Visual Studio Code
- Abra la carpeta en VS Code.
- Asegúrese de tener Python 3.12+.
- (Opcional) Cree un entorno virtual y pruebe scripts auxiliares, pero el back-end se levanta mejor con `vercel dev` para emular el runtime.

## SQL de apoyo (ejemplos)
Cree/importe sus tablas; el sistema es agnóstico al esquema (detecta cualquier tabla en cualquier `schema` distinto a `pg_catalog`/`information_schema`).

## Licencia
MIT

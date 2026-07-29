# Starter App Next.js

Starter kit basado en Next.js 16 con Prisma y SQL Server. No crea una base de
datos: se conecta a una instancia existente.

## Configuración local

```bash
cp .env.example .env
npm install
npm run prisma:generate
npm run dev
```

Actualiza `DATABASE_URL` con las credenciales de SQL Server. Para incorporar el
esquema existente al cliente de Prisma:

```bash
npm run db:pull
npm run prisma:generate
```

## Docker

```bash
cp .env.example .env
docker compose up --build
```

Docker usa `DATABASE_URL_DOCKER`; por defecto apunta a
`host.docker.internal`, que permite llegar al host desde Docker Desktop.
Configura esa variable si la instancia de SQL Server está en otra red. La
aplicación estará disponible en `http://localhost:3000`.


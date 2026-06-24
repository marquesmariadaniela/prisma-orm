# Prisma ORM + PostgreSQL (Docker)

[https://www.prisma.io/docs/prisma-orm/quickstart/postgresql](https://www.prisma.io/docs/prisma-orm/quickstart/postgresql)

---

## Setup

```bash
git clone https://github.com/marquesmariadaniela/prisma-orm.git
cd prisma-orm

npm install
cp .env.example .env
```

---

## Run

```bash
npm run db:up
# wait ~5–10s

npm run db:migrate
npm run db:generate

npm run script
```

## Reset

```bash
npm run db:reset
npm run db:up
# wait ~5–10s

npm run db:migrate
npm run db:generate

npm run script
```

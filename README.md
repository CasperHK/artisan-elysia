# Artisan Elysia

> A Laravel-inspired, lightweight CLI and scaffolding tool for building lightning-fast [ElysiaJS](https://elysiajs.com/) applications on [Bun](https://bun.com/) with a clean Domain-Driven Design (DDD) architecture—completely free of heavy Angular-style dependency injection.

---

## 🚀 Features

* **Lightning Fast:** Built natively for [Bun](https://bun.com/), enabling ultra-fast project scaffolding and binary compilation.
* **Domain-Driven Design (DDD):** Enforces a clean, modular file structure out of the box. Every domain feature is isolated, self-contained, and easy to scale.
* **Laravel-Inspired Artisan Commands:** Familiar CLI syntax (`make:module`, `make:controller`, `make:service`, etc.) to generate boilerplate code without writing it manually.
* **TypeBox-First & Fully Type-Safe:** Automatically provisions TypeBox validation schemas, making it a breeze to leverage Elysia's **Eden Treaty** for end-to-end type safety with your frontend.
* **Zero Magic / No DI Containers:** Plain TypeScript classes and functions. No heavy decorators, complex inversion-of-control containers, or opaque configuration files.

---

## 📦 Installation

Install globally or run directly via Bun:

```bash
# Using bun create (recommended)
bun create artisan-elysia my-app

# Or install globally
bun add -g artisan-elysia

```

---

## 🛠️ CLI Usage Guide

### 1. Initialize a New Project

Scaffold a fresh project structure backed by your choice of database tooling:

```bash
artisan-elysia init my-api
cd my-api
bun install

```

### 2. Generate a Complete Domain Module

Generate an entire domain boundary containing its model, repository, service, and controller in one go:

```bash
artisan-elysia make:module payments

```

This generates the following structured files under `src/modules/payments/`:

* `payments.model.ts` (TypeBox input/output validation schemas)
* `payments.repository.ts` (Data access layer)
* `payments.service.ts` (Pure business logic)
* `payments.controller.ts` (HTTP routes and Eden Treaty endpoints)

---

## 📂 Project Architecture

```text
my-api/
├── src/
│   ├── modules/                 # Isolated domain features
│   │   ├── users/
│   │   │   ├── users.controller.ts
│   │   │   ├── users.service.ts
│   │   │   ├── users.model.ts
│   │   │   └── users.repository.ts
│   │   └── payments/
│   ├── shared/                  # Global utilities, DB connections, and config
│   │   ├── database/
│   │   └── middleware/
│   └── index.ts                 # Main entry point mounting modules via .use()
├── .env
├── package.json
└── tsconfig.json

```

---

## 🚀 Running the Project

Start the development server with Bun's native hot-reloading:

```bash
bun run dev

```

---

## 📜 License

This project is open-source and available under the [MIT License](https://www.google.com/search?q=LICENSE).

# MyStartup: Crowdfunding API

![Go](https://img.shields.io/badge/Go-1.20-00ADD8?style=flat-square&logo=go&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat-square&logo=gin&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

Backend REST API for a crowdfunding platform. Users sign up, upload an avatar, and create campaigns with images; backers fund campaigns through transactions. Built with Gin, GORM, and MySQL, using a repository → service → handler structure per domain, with a GitHub Actions build pipeline.

## Tech stack

- **Go** with the [Gin](https://gin-gonic.com) web framework
- **GORM** with the MySQL driver
- **JWT** authentication middleware
- **GitHub Actions** for build and test on every push

## Project structure

```text
├── auth/          # JWT generation and validation
├── user/          # User entity, repository, service
├── campaign/      # Campaign entity, repository, service
├── transaction/   # Transaction entity, repository, service
├── handler/       # HTTP handlers (Gin)
├── helper/        # API response formatter
├── images/        # Uploaded avatars and campaign images
├── entity tabel   # MySQL schema (DDL)
└── main.go        # Routes and server
```

## Getting started

1. Create a MySQL database and import the schema from the `entity tabel` file:
   ```bash
   mysql -u root -p -e "CREATE DATABASE startup_rahmat"
   mysql -u root -p startup_rahmat < "entity tabel"
   ```
2. Adjust the database DSN in `main.go` if your MySQL user, password, or database name differ.
3. Run the server:
   ```bash
   go mod download
   go run main.go
   ```
   The API listens on `http://localhost:8080`.

## API endpoints

Base path: `/api/v1`. Endpoints marked 🔒 need `Authorization: Bearer <token>`.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/users` | Register a user |
| POST | `/sessions` | Log in and receive a JWT |
| POST | `/email_checker` | Check whether an email is already registered |
| POST 🔒 | `/avatars` | Upload a user avatar |
| GET | `/campaigns` | List campaigns |
| GET | `/campaigns/:id` | Campaign detail |
| POST 🔒 | `/campaigns` | Create a campaign |
| PUT 🔒 | `/campaigns/:id` | Update a campaign |
| POST 🔒 | `/campaigns-image` | Upload a campaign image |
| GET 🔒 | `/campaigns/:id/transactions` | Transactions for a campaign |
| GET 🔒 | `/transactions` | Current user's transactions |

---

## 🇮🇩 Ringkasan

REST API untuk platform crowdfunding: registrasi dan login pengguna, upload avatar, pembuatan campaign beserta gambarnya, dan transaksi pendanaan. Dibangun dengan Go (Gin), GORM, dan MySQL, dengan pipeline build di GitHub Actions. Impor skema dari file `entity tabel`, sesuaikan DSN database di `main.go`, lalu jalankan `go run main.go` (port 8080).

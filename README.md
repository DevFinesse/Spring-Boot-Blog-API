# Blog API

A Spring Boot REST API for a blog platform with authentication, post/category/comment management, JWT security, database persistence, OpenAPI documentation, and Docker support.

## Features

- User registration and login with JWT authentication
- Refresh token and logout support
- Public read access for posts, categories, and comments
- Authenticated create/update/delete for posts and comments
- Admin-only category management
- Pagination, sorting, and search for posts
- Nested comment threads with reply support
- PostgreSQL persistence with Docker Compose setup
- Swagger/OpenAPI UI for API docs
- Spring Boot Actuator health endpoint

## Technologies

- Java 21
- Spring Boot 3.2.5
- Spring Security
- Spring Data JPA / Hibernate
- Spring Web
- Spring Validation
- PostgreSQL
- JWT via JJWT
- SpringDoc OpenAPI / Swagger UI
- Docker / Docker Compose
- Lombok

## Requirements

- Docker
- Docker Compose
- Maven (for local build without Docker)

## Getting started with Docker

From the project root where `docker-compose.yml` is located:

```bash
docker compose up -d --build
```

This starts:

- `blog-postgres` — PostgreSQL database
- `blog-api` — Spring Boot application on port `8080`

### Optional pgAdmin

pgAdmin is defined in the compose file under the `tools` profile. Start it with:

```bash
docker compose --profile tools up -d
```

Then open:

- `http://localhost:5050`

pgAdmin credentials:

- Email: `admin@gmail.com`
- Password: `admin`

## Local build without Docker

```bash
mvn clean package -DskipTests
java -jar target/blog-api-1.0.0.jar
```

## Configuration

The application reads database and JWT settings from environment variables and `application.yml`.

Environment variables used by Docker Compose:

- `DB_HOST` — database host
- `DB_PORT` — database port
- `DB_NAME` — database name
- `DB_USERNAME` — database username
- `DB_PASSWORD` — database password
- `JWT_SECRET` — JWT signing secret
- `SPRING_PROFILES_ACTIVE` — active Spring profile

## API documentation

Swagger UI is available at:

- `http://localhost:8080/swagger-ui.html`

OpenAPI docs:

- `http://localhost:8080/v3/api-docs`

Health endpoint:

- `http://localhost:8080/actuator/health`

## Authentication

- Public routes are accessible without auth
- Protected routes require `Authorization: Bearer <accessToken>`
- Use `/api/v1/auth/login` to get a JWT access token
- Use `/api/v1/auth/refresh` to refresh the access token

## API Endpoints

### Auth

- `POST /api/v1/auth/register`
  - Request: `{ "username": "...", "email": "...", "password": "..." }`
  - Creates a new user

- `POST /api/v1/auth/login`
  - Request: `{ "username": "...", "password": "..." }`
  - Returns `accessToken`, `refreshToken`, `tokenType`, and user info

- `POST /api/v1/auth/refresh`
  - Request: `{ "refreshToken": "..." }`
  - Returns a new access token

- `POST /api/v1/auth/logout`
  - Request: `{ "refreshToken": "..." }`
  - Invalidates the refresh token

### Posts

- `GET /api/v1/posts`
  - Query params: `page`, `size`, `sort`
  - Public list of published posts

- `GET /api/v1/posts/{id}`
  - Get a single post by its ID

- `GET /api/v1/posts/slug/{slug}`
  - Get a single post by slug

- `GET /api/v1/posts/category/{categoryId}`
  - Posts filtered by category

- `GET /api/v1/posts/author/{authorId}`
  - Posts filtered by author

- `GET /api/v1/posts/search?q=keyword`
  - Search posts by keyword

- `GET /api/v1/posts/me`
  - Authenticated user’s own posts

- `POST /api/v1/posts`
  - Create a new post (authenticated)

- `PUT /api/v1/posts/{id}`
  - Update a post (authenticated)

- `DELETE /api/v1/posts/{id}`
  - Delete a post (authenticated)

### Categories

- `GET /api/v1/categories`
  - List categories

- `GET /api/v1/categories/{id}`
  - Get category details

- `GET /api/v1/categories/slug/{slug}`
  - Get category by slug

- `POST /api/v1/categories`
  - Create category (ADMIN only)

- `PUT /api/v1/categories/{id}`
  - Update category (ADMIN only)

- `DELETE /api/v1/categories/{id}`
  - Delete category (ADMIN only)

### Comments

- `GET /api/v1/posts/{postId}/comments`
  - List paginated comments for a post

- `GET /api/v1/comments/{id}`
  - Get a comment by ID with nested replies

- `POST /api/v1/posts/{postId}/comments`
  - Create a comment or reply (authenticated)
  - Body example: `{ "content": "...", "parentId": null }`

- `PUT /api/v1/comments/{id}`
  - Update a comment (authenticated)

- `DELETE /api/v1/comments/{id}`
  - Delete a comment (authenticated)

## Data models

### Category

- `id`, `name`, `slug`, `description`, `postCount`, `createdAt`

### Post

- `id`, `title`, `slug`, `content`, `summary`, `status`, `author`, `category`, `commentCount`, `createdAt`, `updatedAt`

### Comment

- `id`, `content`, `deleted`, `author`, `parentId`, `depth`, `replies`, `createdAt`, `updatedAt`

### Auth response

- `accessToken`, `refreshToken`, `tokenType`, `user`

## Notes

- The project uses Spring Boot 3, so Jakarta EE APIs are provided transitively by the Spring Boot starters.
- Category management is secured with role-based access: only users with `ADMIN` can create, update, or delete categories.
- Comments support nested reply trees and preserve thread structure on deletion.

## Useful commands

```bash
# Build and run in Docker
docker compose up -d --build

# Start pgAdmin as well
docker compose --profile tools up -d

# Stop all compose services
docker compose down

# View logs for all services
docker compose logs -f

# Build without Docker
mvn clean package -DskipTests
```

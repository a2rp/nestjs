# NestJS Notes

![nestjs notes overview](screenshot.png)

A beginner-friendly learning path for building server-side applications with NestJS. It starts with Node.js, setup, modules, controllers, and dependency injection, then moves through validation, security, databases, testing, real-time features, and production practices.

The course contains 40 lessons. Each lesson includes beginner-focused explanations, practical code examples, exercises with answers, and a challenge with a worked solution. The examples are learning material; check version-specific APIs against the official docs before using them in a production application.

NestJS supports TypeScript and JavaScript. The course examples will identify the language and project setup used in each lesson; follow the docs for the NestJS version installed in your project.

## Who this course is for

Learners who know basic JavaScript or TypeScript and want to build structured APIs and backend services. Earlier lessons introduce the framework step by step.

## How to study

1. Work through the lessons in order and run each example in a small NestJS application.
2. Use a separate local or test database for practice; never put credentials in source control.
3. Complete each exercise before checking its answer, then try the challenge and solution.
4. Add runtime validation and authorization to application inputs; TypeScript types alone do not validate network data.
5. Check the official NestJS documentation for the exact framework version and adapter used by your project.

## Suggested prerequisites

Basic command-line use and familiarity with JavaScript are helpful. TypeScript is used in most examples, so learn variables, functions, objects, classes, modules, promises, and `async`/`await` as you go. Install a supported Node.js release and use the package manager selected by your project.

## Lessons

- [Lesson 001: Introduction to NestJS and Server-Side Apps](lessons/001-introduction-to-nestjs.md)

- [Lesson 002: Install Node.js and the Nest CLI](lessons/002-installation-and-nest-cli.md)

- [Lesson 003: Project Structure and Application Bootstrap](lessons/003-project-structure-and-bootstrap.md)

- [Lesson 004: Modules and Feature Organization](lessons/004-modules-and-feature-organization.md)

- [Lesson 005: Controllers and HTTP Routes](lessons/005-controllers-and-http-routes.md)

- [Lesson 006: Providers and Dependency Injection](lessons/006-providers-and-dependency-injection.md)

- [Lesson 007: Route Parameters, Query Values, and Request Bodies](lessons/007-route-parameters-queries-and-bodies.md)

- [Lesson 008: DTOs, Validation, and Transformation](lessons/008-dtos-validation-and-transformation.md)

- [Lesson 009: Pipes and Custom Validation](lessons/009-pipes-and-custom-validation.md)

- [Lesson 010: Exceptions and Error Responses](lessons/010-exceptions-and-error-responses.md)

- [Lesson 011: The NestJS Request Lifecycle](lessons/011-request-lifecycle.md)

- [Lesson 012: Middleware and Request Logging](lessons/012-middleware.md)

- [Lesson 013: Guards and Route Protection](lessons/013-guards-and-route-protection.md)

- [Lesson 014: Authentication and JWT](lessons/014-authentication-and-jwt.md)

- [Lesson 015: Authorization, Roles, and Policies](lessons/015-authorization-roles-and-policies.md)

- [Lesson 016: Custom Decorators and Execution Context](lessons/016-custom-decorators-and-execution-context.md)

- [Lesson 017: Interceptors and Response Serialization](lessons/017-interceptors-and-serialization.md)

- [Lesson 018: Configuration and Environment Variables](lessons/018-configuration-and-environment-variables.md)

- [Lesson 019: REST API Design, Versioning, and Webhooks](lessons/019-rest-api-design-versioning-and-webhooks.md)

- [Lesson 020: OpenAPI and Swagger Documentation](lessons/020-openapi-and-swagger.md)

- [Lesson 021: Database Fundamentals and TypeORM](lessons/021-database-fundamentals-and-typeorm.md)

- [Lesson 022: MongoDB and Mongoose](lessons/022-mongodb-and-mongoose.md)

- [Lesson 023: Prisma and Choosing a Data Access Layer](lessons/023-prisma-and-data-access-choices.md)

- [Lesson 024: Caching and Cache Invalidation](lessons/024-caching-and-cache-invalidation.md)

- [Lesson 025: Events and Task Scheduling](lessons/025-events-and-task-scheduling.md)

- [Lesson 026: Background Jobs and Queues](lessons/026-background-jobs-and-queues.md)

- [Lesson 027: File Uploads, Streaming, and Storage](lessons/027-file-uploads-and-storage.md)

- [Lesson 028: Security: CORS, CSRF, Headers, and Rate Limits](lessons/028-security-cors-csrf-and-rate-limits.md)

- [Lesson 029: Testing Modules, Providers, and Endpoints](lessons/029-testing-modules-and-endpoints.md)

- [Lesson 030: GraphQL and Resolvers](lessons/030-graphql-and-resolvers.md)

- [Lesson 031: WebSockets and Gateways](lessons/031-websockets-and-gateways.md)

- [Lesson 032: Microservices and Transporters](lessons/032-microservices-and-transporters.md)

- [Lesson 033: Custom Providers, Dynamic Modules, and Scopes](lessons/033-custom-providers-dynamic-modules-and-scopes.md)

- [Lesson 034: Lifecycle Hooks, Logging, and Graceful Shutdown](lessons/034-lifecycle-logging-and-shutdown.md)

- [Lesson 035: Observability, Health Checks, and Resilience](lessons/035-observability-health-and-resilience.md)

- [Lesson 036: Performance and Production Deployment](lessons/036-performance-and-production-deployment.md)

- [Lesson 037: HTTP Client, Email, and Internationalization](lessons/037-http-client-email-and-internationalization.md)

- [Lesson 038: Capstone: Build a Task Management API](lessons/038-capstone-task-management-api.md)

- [Lesson 039: Troubleshooting and Common Mistakes](lessons/039-troubleshooting-and-common-mistakes.md)

- [Lesson 040: Glossary and Further Learning](lessons/040-glossary-and-further-learning.md)

## Topic map

- Lessons 001–009: setup, architecture, modules, controllers, dependency injection, requests, DTOs, and pipes.
- Lessons 010–020: errors, lifecycle, middleware, guards, authentication, authorization, interceptors, configuration, REST, and API docs.
- Lessons 021–028: databases, caching, events, queues, files, and application security.
- Lessons 029–037: testing, GraphQL, WebSockets, microservices, advanced modules, observability, deployment, and integrations.
- Lesson 038: end-to-end capstone project.
- Lessons 039–040: troubleshooting and reference material.

## Official references

- [NestJS Documentation](https://docs.nestjs.com/)
- [First Steps](https://docs.nestjs.com/first-steps)
- [Fundamentals](https://docs.nestjs.com/fundamentals)
- [Techniques](https://docs.nestjs.com/techniques)
- [NestJS Security](https://docs.nestjs.com/security/authentication)
- [NestJS Testing](https://docs.nestjs.com/fundamentals/testing)
- [NestJS Deployment](https://docs.nestjs.com/deployment)

Framework APIs and integrations can change between releases. When a code sample differs from your installed version, prefer the official documentation for that version and keep the lesson's underlying concepts.

## License

This project uses the MIT License. See [LICENSE](LICENSE).

# NestJS Notes

A beginner-friendly learning path for building server-side applications with NestJS. It starts with Node.js, setup, modules, controllers, and dependency injection, then moves through validation, security, databases, testing, real-time features, and production practices.

The course contains 40 chapters. Each chapter includes beginner-focused explanations, practical code examples, exercises with answers, and a challenge with a worked solution. The examples are learning material; check version-specific APIs against the official docs before using them in a production application.

NestJS supports TypeScript and JavaScript. The course examples will identify the language and project setup used in each chapter; follow the docs for the NestJS version installed in your project.

## Who this course is for

Learners who know basic JavaScript or TypeScript and want to build structured APIs and backend services. Earlier chapters introduce the framework step by step.

## How to study

1. Work through the chapters in order and run each example in a small NestJS application.
2. Use a separate local or test database for practice; never put credentials in source control.
3. Complete each exercise before checking its answer, then try the challenge and solution.
4. Add runtime validation and authorization to application inputs; TypeScript types alone do not validate network data.
5. Check the official NestJS documentation for the exact framework version and adapter used by your project.

## Suggested prerequisites

Basic command-line use and familiarity with JavaScript are helpful. TypeScript is used in most examples, so learn variables, functions, objects, classes, modules, promises, and `async`/`await` as you go. Install a supported Node.js release and use the package manager selected by your project.

## Chapters

- [Chapter 001: Introduction to NestJS and Server-Side Apps](notes/001-introduction-to-nestjs.md)

- [Chapter 002: Install Node.js and the Nest CLI](notes/002-installation-and-nest-cli.md)

- [Chapter 003: Project Structure and Application Bootstrap](notes/003-project-structure-and-bootstrap.md)

- [Chapter 004: Modules and Feature Organization](notes/004-modules-and-feature-organization.md)

- [Chapter 005: Controllers and HTTP Routes](notes/005-controllers-and-http-routes.md)

- [Chapter 006: Providers and Dependency Injection](notes/006-providers-and-dependency-injection.md)

- [Chapter 007: Route Parameters, Query Values, and Request Bodies](notes/007-route-parameters-queries-and-bodies.md)

- [Chapter 008: DTOs, Validation, and Transformation](notes/008-dtos-validation-and-transformation.md)

- [Chapter 009: Pipes and Custom Validation](notes/009-pipes-and-custom-validation.md)

- [Chapter 010: Exceptions and Error Responses](notes/010-exceptions-and-error-responses.md)

- [Chapter 011: The NestJS Request Lifecycle](notes/011-request-lifecycle.md)

- [Chapter 012: Middleware and Request Logging](notes/012-middleware.md)

- [Chapter 013: Guards and Route Protection](notes/013-guards-and-route-protection.md)

- [Chapter 014: Authentication and JWT](notes/014-authentication-and-jwt.md)

- [Chapter 015: Authorization, Roles, and Policies](notes/015-authorization-roles-and-policies.md)

- [Chapter 016: Custom Decorators and Execution Context](notes/016-custom-decorators-and-execution-context.md)

- [Chapter 017: Interceptors and Response Serialization](notes/017-interceptors-and-serialization.md)

- [Chapter 018: Configuration and Environment Variables](notes/018-configuration-and-environment-variables.md)

- [Chapter 019: REST API Design, Versioning, and Webhooks](notes/019-rest-api-design-versioning-and-webhooks.md)

- [Chapter 020: OpenAPI and Swagger Documentation](notes/020-openapi-and-swagger.md)

- [Chapter 021: Database Fundamentals and TypeORM](notes/021-database-fundamentals-and-typeorm.md)

- [Chapter 022: MongoDB and Mongoose](notes/022-mongodb-and-mongoose.md)

- [Chapter 023: Prisma and Choosing a Data Access Layer](notes/023-prisma-and-data-access-choices.md)

- [Chapter 024: Caching and Cache Invalidation](notes/024-caching-and-cache-invalidation.md)

- [Chapter 025: Events and Task Scheduling](notes/025-events-and-task-scheduling.md)

- [Chapter 026: Background Jobs and Queues](notes/026-background-jobs-and-queues.md)

- [Chapter 027: File Uploads, Streaming, and Storage](notes/027-file-uploads-and-storage.md)

- [Chapter 028: Security: CORS, CSRF, Headers, and Rate Limits](notes/028-security-cors-csrf-and-rate-limits.md)

- [Chapter 029: Testing Modules, Providers, and Endpoints](notes/029-testing-modules-and-endpoints.md)

- [Chapter 030: GraphQL and Resolvers](notes/030-graphql-and-resolvers.md)

- [Chapter 031: WebSockets and Gateways](notes/031-websockets-and-gateways.md)

- [Chapter 032: Microservices and Transporters](notes/032-microservices-and-transporters.md)

- [Chapter 033: Custom Providers, Dynamic Modules, and Scopes](notes/033-custom-providers-dynamic-modules-and-scopes.md)

- [Chapter 034: Lifecycle Hooks, Logging, and Graceful Shutdown](notes/034-lifecycle-logging-and-shutdown.md)

- [Chapter 035: Observability, Health Checks, and Resilience](notes/035-observability-health-and-resilience.md)

- [Chapter 036: Performance and Production Deployment](notes/036-performance-and-production-deployment.md)

- [Chapter 037: HTTP Client, Email, and Internationalization](notes/037-http-client-email-and-internationalization.md)

- [Chapter 038: Capstone: Build a Task Management API](notes/038-capstone-task-management-api.md)

- [Chapter 039: Troubleshooting and Common Mistakes](notes/039-troubleshooting-and-common-mistakes.md)

- [Chapter 040: Glossary and Further Learning](notes/040-glossary-and-further-learning.md)

## Topic map

- Chapters 001–009: setup, architecture, modules, controllers, dependency injection, requests, DTOs, and pipes.
- Chapters 010–020: errors, lifecycle, middleware, guards, authentication, authorization, interceptors, configuration, REST, and API docs.
- Chapters 021–028: databases, caching, events, queues, files, and application security.
- Chapters 029–037: testing, GraphQL, WebSockets, microservices, advanced modules, observability, deployment, and integrations.
- Chapter 038: end-to-end capstone project.
- Chapters 039–040: troubleshooting and reference material.

## Official references

- [NestJS Documentation](https://docs.nestjs.com/)
- [First Steps](https://docs.nestjs.com/first-steps)
- [Fundamentals](https://docs.nestjs.com/fundamentals)
- [Techniques](https://docs.nestjs.com/techniques)
- [NestJS Security](https://docs.nestjs.com/security/authentication)
- [NestJS Testing](https://docs.nestjs.com/fundamentals/testing)
- [NestJS Deployment](https://docs.nestjs.com/deployment)

Framework APIs and integrations can change between releases. When a code sample differs from your installed version, prefer the official documentation for that version and keep the chapter's underlying concepts.

## License

This project uses the MIT License. See [LICENSE](LICENSE).

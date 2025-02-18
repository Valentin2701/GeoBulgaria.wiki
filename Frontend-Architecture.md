# Architecture

## Main architecture

Our app consists of 3 modules:
* Core - contains the core functionality of the project
* Shared - contains elements that are used in more than one place in our project
* Features - Contains all the pages of our project. Their own services, routing modules, etc.

``` plaintext
src/
├── app/
│   ├── core/                      # Core module for global services and singletons
│   │   ├── services/              # Example: Authentication services
│   │   ├── interceptors/          # HTTP interceptors
│   │   ├── guards/                # Routing guards for the application
│   │   ├── validators/            # form validators
│   │   ├── core.module.ts         # Core module definition
│   │   └── core-routing.module.ts # Core routing (if applicable)
│   ├── shared/                    # Shared module for reusable components, pipes, and directives
│   │   ├── components/            # Shared components (e.g., buttons, cards)
│   │   ├── directives/            # Shared directives
│   │   ├── pipes/                 # Shared pipes
│   │   └── shared.module.ts       # Shared module definition
│   ├── features/                  # Feature modules encapsulating app functionality
│   │   ├── feature1/              # Example: User feature
│   │   ├── feature2/              # Example: Product feature
│   │   └── featureN/              # Example: Admin feature
│   ├── app.module.ts              # Root module
│   ├── app.component.ts           # Root component
│   └── app-routing.module.ts      # Global routing
└── assets/                        # Static assets (images, translations, etc.)
└── environments/                  # The environments for the application
│   ├── environment.development.ts # Development (local) environment
│   ├── environment.ts             # Production environment
```

The assets folder contains all the static files in our project

The environments folder contains all the different environments where we run our application

## Core Architecture

``` plaintext
core/
├── services/
│   ├── auth.service.ts           # Handles authentication logic
├── interceptors/                 # Handles global HTTP errors
├── guards/                       # The routing guards
│   ├── auth.guard.ts             # Route guard for unauthenticated users
│   ├── router.guard.ts           # Route guard for protected routes
├── validators/                   # form validators
├── core.module.ts                # Core module definition
├── core-routing.module.ts        # Routing for core features (if any)
```

## Shared Architecture

``` plaintext
shared/
├── components/                   # Components used more than once
├── directives/                   # Shared directives
│   ├── highlight.directive.ts    # Example directive
│   └── auto-focus.directive.ts   # Another example directive
├── pipes/                        # Shared pipes
└── shared.module.ts              # Shared module definition
```

## Features Architecture

``` plaintext
features/user/                    # A current feature
├── components/                   # Components of the feature
├── pages/                        # Different pages for the feature
├── services/                     # Services for the feature
├── models/                       # User interface/type
├── user-routing.module.ts        # Lazy-loaded routing for users
└── user.module.ts                # User feature module definition
```
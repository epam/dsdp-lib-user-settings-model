# AGENTS.md — user-settings-model

> Global code style, Javadoc rules, environment config policy, and Git conventions
> are defined in the Global CLAUDE.md. This file covers only what
> is specific to this library.

## Build & Test Commands

```shell
# Full build: compile + unit tests + checkstyle + coverage
mvn verify

# Build without tests
mvn package -DskipTests

# Unit tests only
mvn test

# Compile only
mvn compile

# Clean build
mvn clean package
```

> There are **no integration tests** in this project (`src/it/java/` does not exist).
> The `mvn failsafe:integration-test` command from the template is not applicable here.

## Architecture

Single-module Maven library (Spring Boot 4.1.x, Java 21). This is a **data model library**
that provides DTOs for the user settings service. It is consumed as a Maven dependency by
other services that need to work with user settings data structures.

### Package structure

```
com.epam.digital.data.platform.settings.model
└── dto/
    ├── SettingsReadDto              # DTO for reading user settings
    ├── SettingsEmailInputDto        # DTO for email input during settings update
    ├── ActivateChannelInputDto      # DTO for activating a communication channel
    ├── SettingsDeactivateChannelInputDto  # DTO for deactivating a channel
    ├── VerificationInputDto         # DTO for verification input
    ├── VerificationCodeExpirationDto # DTO for verification code expiration info
    ├── ChannelReadDto               # DTO for reading channel information
    └── Channel                       # Enum/Model for communication channels
```

### Key patterns

- **DTO-only library**: Contains only data transfer objects for serialization/deserialization.
  No business logic, services, or configuration classes.
- **Validation**: Uses Jakarta validation annotations (`jakarta.validation-api`).
- **Serialization**: Uses Jackson annotations (`jackson-annotations`) for JSON mapping.
- **No Spring Boot auto-configuration**: This is a pure data model library, not a starter.
  Consumers add it as a dependency and use the DTOs directly.

## Code Style

### Language & toolchain
- Java 21, Spring Boot 4.1.x
- Uses Lombok (`@RequiredArgsConstructor`, `@Getter`, `@Setter`, `@NonNull`)
- Use `var` for local variables where the type is obvious from context

### Dependency injection
- **Constructor injection only** — prefer Lombok `@RequiredArgsConstructor` for simplicity
- Never use `@Autowired` field injection
- Annotate beans with `@Component`; use `@Configuration` + `@Bean` for infrastructure

### Logging
- Use SLF4J directly: `private final Logger log = LoggerFactory.getLogger(getClass());`
- For static contexts (utility/helper classes): `private static final Logger LOG = LoggerFactory.getLogger(Foo.class);`
- Instance loggers use `log` (lowercase); static loggers use `LOG` (UPPER_SNAKE_CASE)

### Imports & naming
- **Never** use fully qualified class names inline — always add an import
- Classes: `PascalCase`
- Methods and variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- Packages: `lowercase`

### Formatting
- Max line length: 120 characters
- Indentation: 2 spaces (no tabs)
- Follow Google Java Style Guide

### Javadoc
- Add Javadoc (`/** */`) to all public classes and public/package-private methods
- Include `@param`, `@return`, `@throws` tags where applicable
- Use `{@link}`, `{@code}` for references and inline code
- Use `//` only for short clarifying comments inside method bodies — never to describe
  what a class or method does

### Copyright header
Every new file must carry the Apache 2.0 license header (update year to current):
```java
/*
 * Copyright 2026 EPAM Systems.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

## Testing Conventions

- **Location**: `src/test/java/` — mirrors main source package structure
- **Naming**: `*Test.java`
- **Framework**: JUnit 5 with Spring test context (`@SpringExtension`), AssertJ for assertions
- **Class annotation**: `@ExtendWith(SpringExtension.class)` for tests requiring Spring beans
- **Bean injection**: Use `@Autowired` for test beans; use `@Import(TargetClass.class)` to import
  the class under test
- **Mocks**: Mockito acceptable for external dependencies; prefer actual Spring beans for
  integration with auto-configuration
- **Assertions**: AssertJ (`assertThat(...)`) for fluent assertions
- **Method naming**: `testXxx` or `shouldXxx` style (e.g., `testMessageResolver`)
- **Lifecycle**: `@BeforeEach` for shared setup; typically no teardown needed

### Coverage exclusions (Sonar)
The following are excluded from coverage enforcement and do not need tests:
- DTO classes — data transfer objects with auto-generated getters/setters (Lombok)

## Git Conventions

- Commit message format: `[TICKET-ID] Short description` (imperative, under 72 chars)
- Run `mvn verify` before committing
- Never create git worktrees

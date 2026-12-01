# Guia Tecnica: Convenciones de Backend, Persistencia y Seguridad OAuth2

> **Alcance:** Patrones reales de implementacion en Java 25, Spring Boot 4, JPA/Flyway y Spring Authorization Server que no cubre el compilador ni estan detallados en `docs/constitution.md`.

## 1. Cuando Aplica

- Al crear o modificar DTOs, servicios o excepciones en `src/main/java/com/calevin/hodor/application/`.
- Al crear o modificar entidades JPA, repositorios o migraciones en `src/main/java/com/calevin/hodor/infrastructure/persistence/` y `src/main/resources/db/migration/`.
- Al modificar cadenas de filtros, claims JWT o gestion de clientes en `src/main/java/com/calevin/hodor/infrastructure/security/` e `infrastructure/web/`.

## 2. Reglas y Convenciones

- **DTOs como `record` inmutables:** Todos los contratos en `application/dtos/` deben ser `record` de Java (sin Lombok) con validaciones declarativas `jakarta.validation.constraints.*` y validacion `@Valid @RequestBody` en el controlador. Los responses nunca exponen `password` ni `clientSecret`.
- **Lombok diferenciado por capa:**
  - En servicios, controladores y clases de configuracion: usar `@RequiredArgsConstructor` sobre campos `private final` (y `@Slf4j` si requiere logging).
  - En entidades JPA (`infrastructure/persistence/entities/`): usar `@Getter`, `@Setter`, `@Builder`, `@NoArgsConstructor` y `@AllArgsConstructor`, con `@Builder.Default` en flags y colecciones inicializadas. Prohibido usar `@Data` en entidades JPA por conflictos de `equals`/`hashCode` con proxies de Hibernate.
- **Modelado JPA y Flyway:** Usar `UUID` con `@GeneratedValue(strategy = GenerationType.UUID)` y marcas temporales `OffsetDateTime` con `@CreationTimestamp`/`@UpdateTimestamp`. Mantener la sincronia bidireccional en relaciones `@OneToMany` mediante metodos helper (como `UserEntity.addAuthority`). Toda evolucion de esquema nace en `src/main/resources/db/migration/V<N>__<descripcion>.sql` (`ddl-auto=none` y `spring.session.jdbc.initialize-schema=never`).
- **Actualizacion parcial de clientes OAuth2:** Al modificar un `RegisteredClient` existente, reconstruirlo siempre con `RegisteredClient.from(existing)` para preservar `id`, `clientSecret` y configuraciones no provistas en el payload.
- **Doble `SecurityFilterChain` ordenada y claims JWT:**
  - `@Order(1)` (`AuthorizationServerConfig`): gestiona exclusivamente los endpoints del protocolo OAuth2/OIDC, consentimiento en `/oauth2/consent`, `/.well-known/jwks.json` y firma RS256 respaldada por `KeyRepository`.
  - `@Order(2)` (`SecurityConfig`): gestiona `/api/admin/**` (protegido por `ROLE_ADMIN` y `@PreAuthorize`), login/logout de sesiones web (`POST /logout`) y recursos estaticos.
  - `JwtTokenCustomizerConfig` inyecta `authorized_systems` y `roles` en `ACCESS_TOKEN`. `SecurityConfig.jwtAuthenticationConverter()` mapea el claim `authorities` con prefijo vacio (`setAuthorityPrefix("")`).
- **Excepciones actuales:** Las excepciones de dominio en `application/exceptions/` (ej. `ClientNotFoundException`) usan `@ResponseStatus`. Los servicios lanzan `IllegalArgumentException` o `IllegalStateException` para violaciones de invariantes. Nota: `@RestControllerAdvice` esta prescrito en `docs/constitution.md`, pero aun no se encuentra implementado en el repositorio; no asumas su existencia al escribir controladores o tests.

## 3. Patron de Referencia (Ejemplo Real)

DTO inmutable con validacion en `src/main/java/com/calevin/hodor/application/dtos/ClientUpdateRequest.java`:

```java
// DTO de entrada inmutable con validacion declarativa sobre elementos de coleccion
public record ClientUpdateRequest(
        @Pattern(regexp = "^https?://.+", message = "redirectUri must be a valid HTTP/HTTPS URL")
        String redirectUri,

        @Size(min = 1, message = "scopes must not be empty if provided")
        Set<@NotBlank String> scopes,

        @Positive(message = "accessTokenTimeoutMinutes must be greater than zero")
        Long accessTokenTimeoutMinutes
) {
}
```

Entidad JPA sin `@Data` en `src/main/java/com/calevin/hodor/infrastructure/persistence/entities/UserEntity.java`:

```java
// Entidad JPA con Lombok seguro para Hibernate y valor por defecto en Builder
@Entity
@Table(name = "users")
@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class UserEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.EAGER)
    @Builder.Default
    private Set<AuthorityEntity> authorities = new HashSet<>();
}
```

## 4. Errores Frecuentes a Evitar

- Evitar `@Data` en entidades JPA -> usar `@Getter`, `@Setter`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor`.
- Evitar reconstruir `RegisteredClient` desde cero en actualizaciones parciales -> usar `RegisteredClient.from(existing)` para no perder `clientSecret` ni timeouts previos.
- Evitar agregar reglas de rutas administrativas en el `SecurityFilterChain` `@Order(1)` -> ubicarlas en `@Order(2)` (`SecurityConfig`) para no interferir con el matcher del Authorization Server.
- Evitar olvidar `@Builder.Default` en colecciones o booleanos inicializados de entidades JPA -> sin el, el builder de Lombok sobreescribe el valor inicial con `null` o `false`.

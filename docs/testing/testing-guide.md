# Guia Tecnica: Testing en Spring Boot 4 y Testcontainers

> **Alcance:** Paquetes actualizados de Spring Boot 4.0.4, configuracion de slice tests y pruebas de integracion con PostgreSQL real en `src/test/`.

## 1. Cuando Aplica

- Al crear o modificar tests unitarios de servicios en `src/test/java/com/calevin/hodor/application/`.
- Al crear o modificar slice tests web o JPA en `src/test/java/com/calevin/hodor/infrastructure/`.
- Al crear o modificar pruebas de contexto completo (`@SpringBootTest`) en `src/test/java/com/calevin/hodor/`.

## 2. Reglas y Convenciones

- **Imports de Spring Boot 4 (no usar paquetes de Spring Boot 3):**
  - `@WebMvcTest`: `org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest`.
  - `@DataJpaTest`: `org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest`.
  - `@AutoConfigureTestDatabase`: `org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase`.
  - Mocks en contexto Spring: usar `@MockitoBean` (`org.springframework.test.context.bean.override.mockito.MockitoBean`), nunca el obsoleto `@MockBean`.
- **Tests unitarios de servicios:** Anotar con `@ExtendWith(MockitoExtension.class)`, usar `@Mock` / `@InjectMocks`, `@DisplayName` descriptivo en espanol, aserciones AssertJ (`assertThat`, `assertThatThrownBy`) y `ArgumentCaptor` para verificar argumentos mutados o construidos.
- **Slice tests WebMvc (`@WebMvcTest`):**
  - Importar `@Import(SecurityConfig.class)` para validar reglas reales de autorizacion y redirecciones.
  - Declarar `@MockitoBean` para `SessionRegistry` cuando se importa `SecurityConfig`, ya que forma parte de sus dependencias.
  - Simular identidad con `@WithMockUser(roles = "ADMIN")` y adjuntar `csrf()` en peticiones mutadoras si aplica; instanciar `new ObjectMapper()` directamente cuando no se inyecta en el slice.
- **Tests de repositorios (`@DataJpaTest`) e integracion (`@SpringBootTest`):**
  - Usar siempre PostgreSQL real (`postgres:17-alpine`) mediante `@Testcontainers`, `@Container` y `@ServiceConnection`. En `@DataJpaTest` agregar `@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)`.
  - En `@SpringBootTest`, definir propiedades de prueba para `hodor.admin.*` y `hodor.auth.issuer-url` para satisfacer la validacion fail-fast de `AdminSeeder` sin depender de un archivo `.env` local.

## 3. Patron de Referencia (Ejemplo Real)

Slice test de controlador en `src/test/java/com/calevin/hodor/infrastructure/web/AdminControllerTest.java`:

```java
// Slice test WebMvc con paquetes de Spring Boot 4 y SecurityConfig real
@WebMvcTest(AdminController.class)
@Import(SecurityConfig.class)
class AdminControllerTest {

    @Autowired
    private MockMvc mockMvc;

    private final ObjectMapper objectMapper = new ObjectMapper();

    @MockitoBean
    private UserAdminService userAdminService;

    @MockitoBean
    private ClientManagementService clientManagementService;

    @MockitoBean
    private org.springframework.security.core.session.SessionRegistry sessionRegistry;
}
```

Test de integracion con PostgreSQL 17 y propiedades fail-fast en `src/test/java/com/calevin/hodor/HodorApplicationTests.java`:

```java
// Contexto completo con Testcontainers y propiedades obligatorias de AdminSeeder
@SpringBootTest(properties = {
        "hodor.admin.username=test-admin",
        "hodor.admin.password=test-pass",
        "hodor.admin.client-id=test-client-id",
        "hodor.admin.client-secret=test-client-secret",
        "hodor.auth.issuer-url=https://hodor-java-auth.calevin.com"
})
@Testcontainers
class HodorApplicationTests {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17-alpine");
}
```

## 4. Errores Frecuentes a Evitar

- Evitar importar `org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest` o `@MockBean` -> usar los paquetes de Spring Boot 4 y `@MockitoBean`.
- Evitar omitir las propiedades `hodor.admin.*` en `@SpringBootTest` -> provoca fallo al arrancar el contexto por el fail-fast de `AdminSeeder`.
- Evitar ejecutar `./mvnw test` fuera del devShell de Nix o sin daemon de Docker accesible -> prefijar siempre con `direnv exec .` y verificar conectividad con Docker para suites `@Testcontainers`.

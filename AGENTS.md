<!-- BEGIN seb-harness:managed -->
<!-- BLOQUE GESTIONADO POR seb-harness. NO EDITAR: se actualiza en cada install.sh -->
# Gobernanza del Proyecto (`seb-harness`)

Este repositorio opera bajo **`seb-harness`** (SDD + Verificación Determinista).

## Fuentes de Verdad Base
1. **`docs/constitution.md`**: Ley suprema de arquitectura, stack, dominio y estilo (si no existe, ejecuta `seb-iniciador`).
2. **`MEMORY.md`**: Callejones sin salida, restricciones técnicas y decisiones históricas.

## Enrutamiento Operativo
- **Flujo SDD completo** (features, cambios de arquitectura, contratos públicos, nuevas dependencias o riesgo medio/alto): **lee `.agents/SEB-HARNESS.md` antes de actuar** y delega el control al binario `.seb/bin/seb` (`status`, `help`, `spec-next`, `plan-lock`, `verify`, `oneoff`).
- **Flujo Rápido (`FAST`)** (solo cambios menores de bajo riesgo, `<= 4` archivos y `<= 100` líneas por defecto, sin cambios de arquitectura/contratos/dependencias): **se inicia únicamente invocando el skill `seb-fast-task`** (`.agents/skills/seb-fast-task/SKILL.md`), que genera 2 artefactos acotados sellados y verificados con `.seb/bin/seb`.
<!-- END seb-harness:managed -->

## Instrucciones Propias del Proyecto

### Comandos Esenciales

```bash
direnv exec . ./mvnw clean compile   # Compilacion (requiere devShell Nix para JAVA_HOME)
direnv exec . ./mvnw test            # Suite completa (integracion requiere Docker)
direnv exec . ./mvnw test-compile    # Compilacion estricta y validacion de anotaciones
docker compose up -d                 # PostgreSQL 17 local para desarrollo
```

### Arquitectura (Vista Macro)

- **Stack:** Java 25 (Virtual Threads), Spring Boot 4.0.4, Spring Security OAuth2 Authorization Server, Spring Data JPA, Spring Session JDBC, Flyway, PostgreSQL 17 y Thymeleaf.
- **Estructura raiz:** `src/main/java/com/calevin/hodor/` (`application/` e `infrastructure/`), `src/main/resources/` (configuracion, `db/migration/` y vistas `templates/`), `src/test/` (unitarios, slice tests y Testcontainers), `docs/` (constitucion, casos de uso y guias) y `specs/` (artefactos SDD).
- **Estilo arquitectonico:** Monolito modular IdP (OAuth2/OIDC con firma RS256) organizado en capas de aplicacion e infraestructura desacopladas, con esquema gestionado por Flyway (`database-first`).

### Documentacion (Progressive Disclosure)

- **No leas toda la documentacion por adelantado.**
- Consulta unicamente el archivo que corresponda a tu tarea actual segun este mapa:

| Cuándo leer | Ruta |
| :--- | :--- |
| Antes de disenar cambios, tocar arquitectura o agregar dependencias | `docs/constitution.md` |
| Ante errores de entorno (NixOS/Docker) o antes de proponer enfoques tecnicos | `MEMORY.md` |
| Al consultar o modificar comportamiento funcional del sistema | `docs/use-cases/README.md` |
| Al implementar DTOs, entidades JPA, migraciones Flyway o seguridad OAuth2 | `docs/backend/conventions.md` |
| Al escribir o depurar tests en Spring Boot 4, MockMvc o Testcontainers | `docs/testing/testing-guide.md` |

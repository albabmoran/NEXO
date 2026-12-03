# Seguridad

> La seguridad no es un módulo final: se diseña desde el modelo de datos. En un TFG de criminología, además, hay **responsabilidad ética y legal** sobre los datos tratados.

## 1. Modelo de amenazas (resumen)

| Activo | Amenaza | Impacto | Mitigación |
|--------|---------|---------|------------|
| Credenciales | Robo, fuerza bruta | Alto | Argon2id, rate limiting, tokens cortos, HTTPS. |
| Datos de casos | Acceso de otro usuario (IDOR) | Muy alto | Comprobar propiedad en **cada** petición. |
| Tokens | XSS, robo | Alto | Cookie `HttpOnly`/`Secure`, CSP, expiración. |
| BD | Inyección SQL | Alto | ORM parametrizado, sin SQL concatenado. |
| Subidas | Malware, path traversal | Medio | Validar tipo/tamaño, nombres seguros, no ejecutar. |
| LLM | Fuga de datos sensibles | Alto | Modelo local por defecto, consentimiento, minimización. |
| Configuración | Secretos en Git | Alto | `.env` ignorado, secretos por entorno. |
| Disponibilidad | Abuso, bucles | Medio | Rate limiting, límites de cuerpo, timeouts. |

## 2. Autenticación

### 2.1 Contraseñas con Argon2id

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(
    time_cost=3,        # iteraciones
    memory_cost=65536,  # 64 MiB
    parallelism=4,
    hash_len=32,
    salt_len=16,
)

def hash_password(password: str) -> str:
    return ph.hash(password)

def verify_password(password: str, hashed: str) -> bool:
    try:
        return ph.verify(hashed, password)
    except VerifyMismatchError:
        return False
```

- Nunca guardes contraseñas en claro.
- Nunca uses MD5/SHA1/SHA256 solos.
- Argon2 genera salt automáticamente.
- Si cambias parámetros, usa `ph.check_needs_rehash()` y rehashea en el login.

### 2.2 Política de contraseñas

- Mínimo **12 caracteres** (mejor longitud que complejidad).
- Permitir frases de paso y gestores de contraseñas.
- Comprobar contra listas de contraseñas filtradas (opcional: `Have I Been Pwned` k-anonymity).
- No imponer cambios periódicos arbitrarios.
- Limitar intentos (ver §7).

### 2.3 JWT: access + refresh

| Token | Duración | Uso | Almacenamiento |
|-------|----------|-----|----------------|
| **Access** | 15–30 min | Autorizar peticiones. | Memoria o cookie `HttpOnly`. |
| **Refresh** | 7 días | Renovar access. | Cookie `HttpOnly` + rotación, o BD/Redis. |

Buenas prácticas:
- Firma `HS256` con secreto largo, o `RS256` si hay varios servicios.
- Claims: `sub`, `iat`, `exp`, `jti` (identificador único), `type`.
- **Rotación de refresh** + detección de reutilización (revocar familia).
- `logout` revoca el refresh (BD/Redis) y borra la cookie.
- Nunca metas datos sensibles en el payload (es legible).

```python
from datetime import datetime, timedelta, timezone
from jose import jwt

def create_token(sub: str, kind: str, secret: str, minutes: int) -> str:
    now = datetime.now(timezone.utc)
    return jwt.encode(
        {"sub": sub, "type": kind, "iat": now, "exp": now + timedelta(minutes=minutes)},
        secret, algorithm="HS256",
    )
```

### 2.4 Dónde guardar el token en el frontend

| Opción | XSS | CSRF | Recomendación |
|--------|-----|------|---------------|
| `localStorage` | Vulnerable | No | Evitar si puedes. |
| Cookie `HttpOnly` + `Secure` + `SameSite=Lax/Strict` | Mitigado | Requiere protección | **Recomendado**. |
| Memoria (variable) | Mitigado | No | Se pierde al recargar; combinar con refresh. |

Si usas cookies, añade protección CSRF (token o `SameSite` estricto).

## 3. Autorización (el error más común: IDOR)

**Regla:** cada petición que toque un recurso debe verificar que el recurso pertenece al usuario autenticado.

```python
async def get_owned_case(db: AsyncSession, case_id: UUID, user_id: UUID) -> Case:
    case = await db.get(Case, case_id)
    if case is None or case.user_id != user_id:
        raise HTTPException(status_code=404, detail="Caso no encontrado")
    return case
```

- Devuelve **404**, no 403, para no revelar la existencia de recursos ajenos.
- Aplica la comprobación en **todos** los recursos hijos (entidades, relaciones, fuentes, eventos, documentos).
- No confíes en `case_id` de la URL sin validar.
- Los permisos viven en la API; la UI solo oculta botones.

## 4. Validación de entrada y salida

- **Entrada:** Pydantic con límites (`min_length`, `max_length`, `ge`, `le`, `pattern`).
- **Salida:** `response_model` para filtrar campos (nunca devuelvas `password_hash`).
- **Reglas de negocio:** validaciones explícitas en el servicio (p. ej. entidades del mismo caso).
- **Nunca** uses `assert` para validar entrada (se elimina con `-O`).

```python
class EntityCreate(BaseModel):
    type: EntityType
    name: str = Field(min_length=1, max_length=200)
    description: str | None = Field(default=None, max_length=5000)
    attributes: dict[str, Any] = Field(default_factory=dict)
```

## 5. Inyección SQL

- Usa **SQLAlchemy** con parámetros; nunca concatenes cadenas.
- Si escribes SQL crudo, usa `text("... :param ...")` con bind params.
- Valida y limita los filtros dinámicos (no permitas `ORDER BY` arbitrario desde la URL).

## 6. CORS

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,   # lista explícita, no "*"
    allow_credentials=True,
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

- En desarrollo: `http://localhost:3000`.
- En producción: solo el dominio real.
- Nunca `allow_origins=["*"]` con credenciales.

## 7. Rate limiting y abuso

| Endpoint | Límite sugerido |
|----------|-----------------|
| `POST /auth/login` | 5–10 intentos/min por IP + email. |
| `POST /auth/register` | 3/min por IP. |
| `POST /suggestions` | 5/min por usuario (coste LLM). |
| `POST /export/pdf` | 3/min por usuario. |
| General | 60–120 req/min por IP. |

Implementación simple con Redis (ventana fija/deslizante) o middleware en memoria para el MVP (documentando su limitación en multi-worker).

## 8. Cabeceras de seguridad

```text
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'self'; img-src 'self' data: blob:; style-src 'self' 'unsafe-inline'; script-src 'self'
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

En Next.js pueden configurarse en `next.config.js` (headers) o en un proxy.

## 9. Subida de ficheros

- Validar **extensión y MIME real** (no solo el nombre).
- Limitar tamaño (p. ej. 10 MB) y número.
- Guardar con **nombre generado** (UUID), no el original.
- No ejecutar nunca el contenido.
- Servir con `Content-Disposition: attachment` si es descarga.
- Para RAG, extraer texto y **no** exponer el binario públicamente.
- Analizar PDFs con cuidado (malware); en un TFG, acepta solo formatos de texto/PDF y documenta el límite.

## 10. Secretos y configuración

- `.env` **nunca** en Git; `.env.example` sí.
- `JWT_SECRET` largo y aleatorio (`openssl rand -hex 32`).
- Contraseñas de BD distintas por entorno.
- En producción, gestor de secretos del proveedor.
- Rota secretos si se filtran.
- No loguees tokens ni contraseñas.

## 11. Privacidad, GDPR y ética OSINT

Este proyecto trata **datos personales** potencialmente sensibles. Aunque sea académico, documenta:

| Principio | Aplicación |
|-----------|------------|
| **Licitud** | Solo datos de fuentes abiertas y con finalidad académica/analítica. |
| **Minimización** | Guarda solo lo necesario para el caso. |
| **Finalidad** | Análisis criminológico; no perfilado ni vigilancia. |
| **Seguridad** | Acceso por propietario, cifrado en tránsito, backups protegidos. |
| **Conservación** | Política de borrado; no conservar indefinidamente. |
| **Derechos** | Posibilidad de exportar/borrar datos del caso. |
| **Transparencia** | Aviso de uso de IA y de sus límites. |
| **No daño** | No exponer datos de víctimas ni menores innecesariamente. |

### 11.1 Marco normativo de referencia

| Norma / estándar | Qué aporta al proyecto |
|------------------|------------------------|
| **RGPD** (Reglamento UE 2016/679) | Licitud, transparencia, limitación de finalidad, minimización, exactitud y seguridad. |
| **LOPDGDD** (LO 3/2018) | Desarrollo del RGPD en España; especial atención a categorías especiales (art. 9) y datos de condenas/infracciones (art. 10). |
| **LO 7/2021** | Tratamiento de datos por autoridades competentes con fines de prevención, investigación y enjuiciamiento penal. |
| **Ley 5/2014** (Seguridad Privada) | Límites de la investigación privada: interés legítimo, necesidad, idoneidad y proporcionalidad. |
| **Berkeley Protocol** (OHCHR & HRC, 2022) | Dignidad, minimización, prevención de daños y preservación de metadatos en investigaciones digitales de fuentes abiertas. |

> El prototipo es **académico** y no sustituye a una autoridad competente. Aun así, la memoria debe explicar por qué el tratamiento es lícito, proporcionado y limitado a la finalidad del TFG.

### 11.2 Conservación de evidencia y trazabilidad

| Necesidad | Implementación |
|-----------|----------------|
| La web cambia o desaparece | Guardar `archived_url` (p. ej. Wayback Machine) y `accessed_at`. |
| Demostrar integridad | Guardar `content_hash` (SHA-256) y `captured_at`. |
| Justificar interpretaciones | `context` en entidad/relación y `notes` en la fuente. |
| Auditar decisiones | `audit_log` y estado de cada sugerencia (`pending`/`accepted`/`rejected`). |
| Separar hecho, interpretación e hipótesis | Intensidad 1–5, confianza 0–1 y revisión humana explícita. |

**Límite explícito:** el sistema **no verifica** la veracidad de una fuente ni convierte un vínculo en prueba de delito. Registra el dato, su origen y el contexto para que el criminólogo lo evalúe.

**IA:** si usas un LLM externo, informa y pide consentimiento; por defecto, modelo local. **Nunca** envíes datos del caso a un tercero sin control.

> Incluye en la memoria un apartado de **consideraciones éticas y legales**. En criminología se valora especialmente.

## 12. Logging y auditoría

- Loguea eventos de seguridad: login fallido, cambios de contraseña, accesos denegados.
- **No** loguees contraseñas, tokens ni datos sensibles completos.
- Usa un `request_id` para trazar.
- El `audit_log` (should) registra cambios de datos y decisiones sobre sugerencias.

## 13. Backups

- Backup diario de PostgreSQL (`pg_dump`) y retención definida.
- Prueba **restaurar**, no solo hacer backup.
- Cifra los backups si contienen datos personales.
- No versiones backups en Git.

## 14. Mapa con OWASP Top 10 (2021)

| Riesgo | En NEXO |
|--------|---------|
| A01 Broken Access Control | Comprobación de propiedad en cada recurso; 404 en vez de 403. |
| A02 Cryptographic Failures | Argon2id, HTTPS, secretos fuertes, no datos sensibles en JWT. |
| A03 Injection | ORM parametrizado, Pydantic, sin SQL concatenado. |
| A04 Insecure Design | Modelo de amenazas, límites de RAG, human-in-the-loop. |
| A05 Security Misconfiguration | CORS explícito, cabeceras, contenedores no-root, `.env` fuera de Git. |
| A06 Vulnerable Components | Versiones fijadas, Dependabot, actualizar dependencias. |
| A07 Auth Failures | Rate limiting, tokens cortos, rotación de refresh, política de contraseñas. |
| A08 Data Integrity Failures | Validación de JSON del LLM, integridad referencial, auditoría. |
| A09 Logging Failures | Logs de seguridad sin datos sensibles, `request_id`. |
| A10 SSRF | No aceptar URLs arbitrarias para fetch; si se hace, allowlist. |

## 15. Checklist de seguridad

- [ ] Contraseñas con Argon2id y salt.
- [ ] Access token corto + refresh con rotación.
- [ ] Logout revoca refresh.
- [ ] Propiedad comprobada en todos los recursos.
- [ ] Validación Pydantic en todas las entradas.
- [ ] `response_model` en todas las salidas.
- [ ] Sin SQL concatenado.
- [ ] CORS explícito.
- [ ] Rate limiting en auth y RAG.
- [ ] Cabeceras de seguridad.
- [ ] Subidas validadas (tipo, tamaño, nombre).
- [ ] Secretos fuera de Git.
- [ ] HTTPS en producción.
- [ ] Contenedor no-root.
- [ ] Aviso de privacidad y de uso de IA.
- [ ] Backups probados.
- [ ] Dependencias actualizadas.

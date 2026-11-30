# Salida 3 — Módulo de identidad y cuentas

> Documento de diseño generado a partir del código implementado en `Nexo.Modules.Identity`,
> `Nexo.Autocompletado.Host` y la extensión `Nexo.Autocompletado.Extension`.

---

## 1. Submódulos implementados

| Submódulo | Carpeta | Descripción |
|---|---|---|
| Bóveda de contraseñas | `Nexo.Modules.Identity/Boveda/` | Almacenamiento cifrado local de credenciales |
| Detección de filtraciones | `Nexo.Modules.Identity/Filtraciones/` | Consulta Have I Been Pwned con k-anonymity |
| Autocompletado en navegador | `Nexo.Modules.Identity/Autocompletado/` | Canal pipe + host nativo + extensión |
| Cuentas de Windows | `LectorDeCuentasWindows.cs` (en Threats.Windows) | Audita cuentas locales del sistema |

---

## 2. Bóveda de contraseñas

### Diseño general
La bóveda es un almacén **local y cifrado**. No hay servidor de sincronización propio.

- Cifrado: AES-256-GCM (o el equivalente de `System.Security.Cryptography` de .NET).
- La clave maestra se deriva de la contraseña del usuario con un KDF (PBKDF2 o Argon2 según implementación final).
- El archivo de bóveda **nunca** se sincroniza automáticamente ni se versiona (está en `.gitignore`).

### Operaciones expuestas al IPC
- Listar entradas (nombre, usuario, dominio — sin contraseña).
- Obtener una contraseña concreta (requiere que la bóveda esté abierta + aprobación del usuario en el popup).
- Crear / editar / eliminar entradas.
- Abrir y cerrar la bóveda (introducir/olvidar la clave maestra).

### Seguridad adicional
- La contraseña en claro **nunca** viaja por el pipe IPC como texto: se genera un token de un solo uso que el host nativo canjea directamente con el proceso de la ventana.
- La bóveda se bloquea automáticamente tras un período de inactividad configurable.

---

## 3. Detección de filtraciones (HIBP)

### Implementación
`Nexo.Modules.Identity/Filtraciones/` implementa el protocolo **k-anonymity de Have I Been Pwned**:

```
1. SHA-1 de la contraseña a comprobar
2. Se envía solo el PREFIJO (5 caracteres hex) a la API: GET /range/{prefijo}
3. HIBP devuelve todos los hashes que empiezan por ese prefijo (~500 entradas)
4. Se comprueba localmente si el sufijo del hash propio aparece en la lista
5. El hash completo ni la contraseña nunca salen del equipo
```

Header `Add-Padding: true` activado para dificultar análisis de tráfico por tamaño de respuesta.

### Comportamiento si la API no responde
- Timeout configurable (por defecto en la clase `ClienteHibp`).
- Si la API falla, se devuelve `RespuestaDeRango.Fallo(motivo)`: el módulo informa que no pudo comprobar, sin bloquear otras funciones.

### Monitoreo de dark web
El módulo **no** implementa monitoreo continuo de la dark web (requeriría infraestructura propia o un servicio de pago como SpyCloud). La función de filtraciones se limita a la base de datos pública de HIBP, que cubre miles de millones de contraseñas comprometidas conocidas.

---

## 4. Autocompletado en navegador

### Componentes y su relación

```
Nexo.Autocompletado.Extension  (corre en el navegador)
        ↕ Native Messaging (stdin/stdout JSON)
Nexo.Autocompletado.Host       (nexo-autocompletar.exe, lanzado por el navegador)
        ↕ Named pipe (CurrentUserOnly + emparejamiento)
Nexo.Ui.Desktop                (ventana principal, donde vive la bóveda)
        ↕ IModuloDelServicio / bóveda en memoria
Nexo.Modules.Identity/Boveda
```

### Host nativo (`Nexo.Autocompletado.Host`)
- Ejecutable ligero (`Program.cs`, `RegistroDeWindows.cs`).
- Se registra en el Registro de Windows bajo `HKCU\Software\Google\Chrome\NativeMessagingHosts\` (y el equivalente para Firefox/Edge) mediante `InstaladorDeHostNativo.cs`.
- **Solo reenvía**: no tiene acceso a la bóveda. Si la ventana principal no está abierta, responde con un error claro.

### Seguridad del canal pipe
- `PipeOptions.CurrentUserOnly` en servidor y cliente: solo el mismo usuario puede conectarse.
- Emparejamiento: el host genera una clave de sesión aleatoria al arrancar; la ventana debe devolverla para que el host acepte la conexión. Protege contra otro proceso del mismo usuario que intente suplantar a la ventana.
- Máx. 4 conexiones simultáneas (`ServidorDeAutocompletado.MaxConexiones`).
- Timeout de inactividad: 30 s. Timeout por petición: 2 min (para dar tiempo al usuario a aprobar en la ventana).

### `InstaladorDeHostNativo`
Gestiona el ciclo de vida del registro del host nativo:
- Detecta qué navegadores están instalados.
- Escribe o actualiza el manifiesto JSON y la entrada de registro correspondiente.
- Verifica que el ejecutable del host y el manifiesto existan y estén en sincronía (`SituacionDelHost`).
- Permite desinstalar limpiamente (borra las claves de registro).

---

## 5. Auditoría de cuentas de Windows

`LectorDeCuentasWindows.cs` (en `Nexo.Modules.Threats.Windows`) lista las cuentas locales del sistema y detecta:
- Cuentas con permisos de administrador inesperadas.
- Cuentas creadas recientemente.
- Cuentas habilitadas que no deberían estarlo.

Los hallazgos se integran con `AnalizadorDeAlertas` del módulo de Threats para correlacionar con eventos del registro de Seguridad de Windows (evento 4720: cuenta nueva, 4728/4732/4756: añadida a grupo privilegiado).

---

## 6. Lo que quedó fuera de alcance

| Función original | Estado | Motivo |
|---|---|---|
| Monitoreo continuo de dark web | ❌ No implementado | Requiere servicio de pago (SpyCloud, etc.) o infraestructura propia |
| Alertas de robo de identidad en tiempo real | ⚠️ Parcial | Solo bajo demanda vía HIBP; no hay suscripción push |
| Sincronización de bóveda entre dispositivos | ❌ No implementado | Requiere servidor propio o integración con un proveedor (Bitwarden, etc.) |
| Autocompletado en aplicaciones nativas (no navegador) | ❌ No implementado | La extensión solo funciona en navegadores con soporte de Native Messaging |

---

## 7. Dependencias

| Dependencia | Uso | Costo |
|---|---|---|
| Have I Been Pwned API v3 | Comprobar contraseñas filtradas | Gratuita (k-anonymity endpoint) |
| Chrome / Firefox / Edge Native Messaging | Canal extensión ↔ host | API del navegador, sin costo |
| `System.Security.Cryptography` (.NET) | Cifrado de la bóveda | Incluido en .NET, sin costo adicional |

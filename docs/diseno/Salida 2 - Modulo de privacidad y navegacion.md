# Salida 2 — Módulo de privacidad y navegación

> Documento de diseño generado a partir del código implementado en `Nexo.Modules.Threats`
> (submódulos de privacidad) y la extensión `Nexo.Autocompletado.Extension`. Este módulo
> no tiene proyecto propio separado; sus funciones se reparten entre Threats, Identity y la
> extensión de navegador.

---

## 1. Qué se implementó realmente

A diferencia de lo que el Prompt 2 planteaba (módulo de privacidad autónomo con VPN incluida,
navegador aislado y anti-deepfake), la implementación distribuyó las funciones entre módulos
existentes siguiendo criterios de cohesión:

| Función | Dónde vive | Estado |
|---|---|---|
| VPN (WireGuard) | `Nexo.Modules.Threats/Vpn/` | ✅ Implementado — levanta/baja túnel |
| Protección cámara web y micrófono | `Nexo.Modules.Threats/Vulnerabilidades/` | ✅ Implementado — audita accesos, no bloquea |
| Anti-phishing (comprobación de enlaces) | `Nexo.Modules.Threats/Enlaces/` | ✅ Implementado — lista local + API |
| Autocompletado seguro en navegador | `Nexo.Autocompletado.Extension` + `Nexo.Modules.Identity` | ✅ Implementado — ver sección 3 |
| Bloqueo de rastreadores | ❌ No implementado | Fuera de alcance |
| Navegador aislado (sandbox) | ❌ No implementado | Fuera de alcance |
| Detección de deepfakes / estafas por SMS | ❌ No implementado | Fuera de alcance |

---

## 2. VPN con WireGuard

### Componentes
- `EjecutorDeWireGuardWindows.cs` — lanza y para el proceso `wireguard.exe` / la interfaz de túnel.
- `LectorDeWireGuardWindows.cs` — lee el estado actual del túnel (activo, bytes transferidos, peer).
- `ModuloVpn.cs` (en `Nexo.Service`) — expone las operaciones al IPC.

### Lo que hace y lo que no hace
- **Sí:** levanta un túnel WireGuard predefinido en el archivo de configuración del usuario.
- **No:** genera claves, negocia con un servidor VPN propio, ni incluye infraestructura de servidores. El usuario aporta su propia configuración de peer (un servidor WireGuard externo, un VPS propio, Mullvad, etc.).

### Requisitos
- WireGuard for Windows instalado en el equipo.
- Archivo de configuración `.conf` con los datos del peer (clave privada, endpoint, AllowedIPs).
- Permisos de administrador para levantar la interfaz de red.

---

## 3. Protección de cámara y micrófono

### Implementación real
`LectorDeDispositivosWindows.cs` y `AnalizadorDeDispositivos.cs` leen el historial de accesos
a la cámara y el micrófono desde el Registro de Windows (`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore`).

**Lo que hace:**
- Muestra qué aplicaciones accedieron a la cámara/micrófono y cuándo.
- Señala aplicaciones desde rutas inusuales (temp, descargas, papelera, carpeta pública).
- Genera una nota en el vault de Obsidian si detecta un acceso nuevo de aplicación no habitual.

**Lo que no hace:**
- No bloquea el acceso en tiempo real (requeriría un driver de filtro de dispositivo).
- No intercepta la señal de audio/vídeo.

---

## 4. Anti-phishing (comprobación de enlaces)

`Nexo.Modules.Threats/Enlaces/` comprueba URLs antes de que el usuario las abra:

- Lista negra local (mantenida por el usuario o descargada periódicamente).
- Opcionalmente: API externa de reputación de URLs.
- La extensión de navegador puede invocar esta comprobación antes de navegar.

---

## 5. Extensión de navegador (`Nexo.Autocompletado.Extension`)

La extensión es la única pieza que corre dentro del navegador. No es un "navegador aislado";
es una extensión para el navegador existente del usuario.

### Archivos
| Archivo | Rol |
|---|---|
| `manifest.json` | Declaración de permisos y puntos de entrada |
| `fondo.js` | Service worker: gestiona el host nativo y el canal de comunicación |
| `nucleo.js` | Lógica central: detecta campos de contraseña, solicita credenciales al host |
| `rellenar.js` | Inyecta el valor en el campo del formulario activo |
| `ventana.html` / `ventana.js` / `ventana.css` | Popup de selección de credencial |

### Flujo de autocompletado
```
Campo de contraseña detectado
  → nucleo.js solicita al service worker
    → fondo.js llama al host nativo (nexo-autocompletar.exe)
      → host reenvía por pipe a la ventana de Nexo
        → ventana consulta la bóveda (Nexo.Modules.Identity)
          → usuario aprueba
            → credencial viaja de vuelta por el mismo camino
              → rellenar.js la introduce en el campo
```

El host nativo **no conoce las contraseñas**: es un reenvío puro. La bóveda solo vive en el
proceso de la ventana principal de Nexo.

### Seguridad del canal
- Pipe con `PipeOptions.CurrentUserOnly` en ambos extremos.
- Emparejamiento con clave de sesión (el host y la ventana se identifican mutuamente antes de intercambiar credenciales).

---

## 6. Lo que quedó fuera de alcance y por qué

| Función | Motivo de exclusión |
|---|---|
| Navegador aislado (tipo Kaspersky Safe Money) | Requiere virtualización o sandbox de proceso, complejidad enorme |
| Bloqueo de rastreadores | Funciona mejor como extensión de navegador independiente (uBlock Origin ya lo hace); duplicar esfuerzo sin valor añadido |
| Detección de deepfakes | No existe API gratuita confiable; el estado del arte requiere ML propio |
| Protección anti-SMS scam | Fuera del alcance de una aplicación de escritorio Windows |

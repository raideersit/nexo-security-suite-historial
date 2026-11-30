# Salida 1 — Módulo de protección contra amenazas

> Documento de diseño generado a partir del código implementado en `Nexo.Modules.Threats` y
> `Nexo.Modules.Threats.Windows`. Refleja lo que realmente se construyó, no el alcance original
> del Prompt 1. El módulo opera completamente en **modo usuario**: detecta y avisa, no bloquea.

---

## 1. Submódulos implementados

| Submódulo | Proyecto | Descripción real |
|---|---|---|
| Tiempo real (USN) | `Nexo.Modules.Threats` / `.Windows` | Monitorea el journal USN de NTFS (`FuenteUsn.cs`). Detecta archivos nuevos/modificados y los pasa al escáner. |
| Escáner (ClamAV) | `Nexo.Modules.Threats` | Envía archivos al daemon ClamAV vía socket. No tiene motor de firmas propio. |
| Cuarentena | `Nexo.Modules.Threats` | Mueve archivos sospechosos a una carpeta aislada con permisos restringidos. Permite restaurar con aprobación UAC. |
| Comportamiento | `Nexo.Modules.Threats` / `.Windows` | Analiza procesos y patrones de acceso vía ETW (`ComportamientoWindows.cs`). |
| Anti-ransomware (copia de seguridad) | `Nexo.Modules.Threats.Windows` | `ProteccionDeCopiaWindows.cs` — copia incremental de carpetas protegidas antes de que se modifiquen. No bloquea cifrado. |
| Señuelos (honeypot) | `Nexo.Modules.Threats.Windows` | `AccesoASenuelosWindows.cs` — crea archivos trampa y dispara alerta si se tocan. |
| Firewall por aplicación | `Nexo.Modules.Threats.Windows` | `AlmacenDeFirewallWindows.cs` + `FuenteDeBloqueosWindows.cs` — lee y escribe reglas de Windows Firewall (netsh/API). No reemplaza el firewall; lo configura. |
| Alertas de intrusión | `Nexo.Modules.Threats` | `AnalizadorDeAlertas.cs` — lee los registros de Seguridad y Sistema de Windows (eventos 4624, 4625, 4720, 4728, 1102, etc.). Detecta fuerza bruta, cuentas nuevas, borrado del log de auditoría. |
| Vulnerabilidades | `Nexo.Modules.Threats` | Tres fuentes: Wi-Fi (`LectorDeWifiWindows.cs`), software desactualizado (`LectorDeWingetWindows.cs`), accesos a dispositivos cámara/micrófono (`LectorDeDispositivosWindows.cs`). |
| Anti-criptojacking | `Nexo.Modules.Threats` / `.Windows` | `LectorDeMineriaWindows.cs` — monitorea CPU/GPU de procesos para detectar minería no autorizada. |
| VPN (WireGuard) | `Nexo.Modules.Threats` / `.Windows` | `EjecutorDeWireGuardWindows.cs` + `LectorDeWireGuardWindows.cs` — levanta/baja un túnel WireGuard. Requiere configuración del peer/servidor externos. |
| Anti-phishing (enlaces) | `Nexo.Modules.Threats` | `Enlaces/` — comprueba URLs contra listas locales y/o API externa. |
| AMSI | `Nexo.Modules.Threats.Windows` | `BackendAmsiWindows.cs` — integra la interfaz AMSI de Windows para analizar scripts (PowerShell, VBScript). |

---

## 2. Decisiones de diseño clave

### Modo usuario puro
Ningún componente usa un driver de kernel (`NexoFsMini` fue descartado). Consecuencia documentada: el módulo **detecta tras el hecho** — el archivo ya se escribió cuando USN lo notifica. No puede bloquear en tiempo real como un minifilter.

### Identidad del llamador (`AccesoAArchivos.cs`)
El servicio corre como SYSTEM. Para evitar el "confused deputy", toda operación sobre el sistema de archivos se ejecuta suplantando la identidad del usuario que originó la solicitud. La suplantación es síncrona (no sobrevive a un `await`).

### ClamAV como motor de firmas
No se construyó un motor propio. El escáner delega en ClamAV vía socket local. Si ClamAV no está instalado, el módulo lo informa pero no falla: el resto de protecciones sigue activo.

### Firewall: configuración, no reemplazo
`AlmacenDeFirewallWindows.cs` gestiona reglas del Windows Firewall existente (API + netsh). No es un firewall independiente; requiere que el Firewall de Windows esté activo.

### Señuelos apagados por omisión
`AccesoASenuelosWindows.cs` no crea señuelos al arrancar. Se activan explícitamente por archivo de configuración, siguiendo el principio de apagado por omisión del proyecto.

---

## 3. Lo que quedó fuera del alcance

| Función original | Estado | Motivo |
|---|---|---|
| Bloqueo de cifrado en tiempo real (anti-ransomware preventivo) | ❌ Fuera de alcance | Requiere minifilter de kernel firmado |
| Modo sigiloso de red | ❌ Fuera de alcance | Requiere driver de red (WFP en kernel) |
| Entorno de rescate (WinPE) | ❌ Fuera de alcance | Fuera del alcance de un proyecto individual |
| Detección de rootkits | ❌ Fuera de alcance | Requiere acceso a kernel |
| Base de firmas propia | ❌ Sustituido | Se usa ClamAV |

---

## 4. Integración con el servicio

Los módulos de amenazas se registran en `Nexo.Service` como `IModuloDelServicio`:

```
NexoWorker
├── ModuloTiempoReal      ← USN + escáner
├── ModuloEscaneo         ← escaneo manual bajo demanda
├── ModuloEscaneoProgramado
├── ModuloFirewall
├── ModuloComportamiento
├── ModuloCopia           ← anti-ransomware pasivo
├── ModuloCuarentena
├── ModuloSenuelos
├── ModuloMineria         ← anti-criptojacking
├── ModuloAlertas         ← intrusión
└── ModuloVpn
```

Toda operación destructiva (mover a cuarentena, activar regla de firewall, restaurar copia) pasa por el flujo **vista previa → token → aprobación UAC**.

---

## 5. Dependencias externas

| Dependencia | Uso | Costo |
|---|---|---|
| ClamAV | Motor de firmas de virus | Gratuito, open source |
| WireGuard for Windows | Túnel VPN | Gratuito, open source |
| HIBP Range API | Filtraciones (ver Salida 3) | Gratuito (k-anonymity) |
| ETW (Windows) | Monitoreo de comportamiento | API del sistema, sin costo |
| USN Journal (Windows/NTFS) | Detección en tiempo real | API del sistema, sin costo |
| AMSI (Windows) | Análisis de scripts | API del sistema, sin costo |

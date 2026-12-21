# Alertas Fusion

Avisos al celular (ntfy) y panel web para la consola Wayne Fusion de la estación.

**Qué hace**
- **Cierre de turno:** ventas por producto (litros y $), descargas, stock de los tanques y alertas del turno. Avisa también si un turno no se cerró a tiempo (06, 14 y 22 hs + 60 min).
- **Alertas configurables:** las creás, editás o pausás desde la pestaña **Alertas** del panel (ver tabla).
- **Panel:** tanques en vivo con autonomía ("alcanza para"), último turno, resumen, gráfico de ventas, historial de turnos y de alertas.
- **Datos protegidos:** los datos del panel se suben cifrados (AES-256) y solo se ven con la clave del panel.

```
PC estación ──(red local)──> Consola Fusion 192.168.0.15
     │
     ├──> ntfy.sh ─────────────────────> app ntfy en el celular
     └──> GitHub (datos.enc.json, reglas.json) <──> Panel en GitHub Pages
```

## Tipos de alerta

| Alerta | Cuándo se controla | Para qué |
|---|---|---|
| Volumen mínimo | cada 5 min | El tanque baja de X litros |
| Nivel mínimo (%) | cada 5 min | Igual, en % de la capacidad |
| Autonomía mínima | cada 5 min | Al ritmo de venta de los últimos 7 días, el combustible alcanza para menos de X horas. Sirve para pedir a tiempo |
| Espacio para descargar | cada 5 min | El vacío del tanque llega a X litros: ya entra el camión |
| Agua máxima | cada 5 min | La altura de agua supera X mm |
| Descarga detectada | en el momento | El tanque sube más de X litros entre dos mediciones |
| Sonda sin medir | cada 5 min | La sonda no actualiza hace más de X minutos |
| Diferencia en el turno | al cierre | Faltante o sobrante entre tanque y surtidores mayor a X litros |
| Ventas bajas en el turno | al cierre | El turno (o un producto) vende menos de X litros: posible surtidor parado |

Cada alerta tiene tanque (o todos), prioridad (normal, alta o urgente), cada cuánto repetir el aviso si sigue activa, aviso opcional cuando se normaliza y una nota. La primera vez el agente crea un juego de alertas de fábrica que después podés modificar.

## 1. ntfy en el celular
1. Instalá **ntfy** (Play Store / App Store).
2. **+** → Suscribirse a un tema → elegí un nombre difícil de adivinar, por ejemplo `alertas-fusion-8k3p`. Va en `config.ini` → `[ntfy] tema`.
3. Opcional: en la suscripción, activá que las alertas *urgentes* suenen aunque el celular esté en silencio.

## 2. Panel en GitHub
1. Creá el repo **Alertas-Fusion** (público) en github.com/guillegastonb.
2. Subí `panel/index.html` (Add file → Upload files → Commit).
3. Settings → **Pages** → *Deploy from a branch*, rama `main`, carpeta `/ (root)` → Save.
   Queda en `https://guillegastonb.github.io/Alertas-Fusion/`
4. Creá un token: tu cuenta → Settings → Developer settings → **Fine-grained tokens** → Generate:
   - Repository access: *Only select repositories* → Alertas-Fusion
   - Permissions → Repository → **Contents: Read and write**
   Usalo en `config.ini` (agente) y en el panel → Alertas → **Conexión** (para poder editar alertas desde ese dispositivo). Podés usar el mismo token o crear uno para cada lado.

## 3. Agente en la PC de la estación
1. Instalá Python (https://www.python.org/downloads/, marcá **Add python.exe to PATH**).
2. Copiá la carpeta `agente` a la PC (ej. `C:\AlertasFusion`).
3. Doble clic en **instalar.bat**: crea `config.ini` y lo abre. Completá:
   - `[fusion]` usuario y clave
   - `[ntfy]` tema
   - `[panel]` token y una **clave_panel** inventada por vos (es la que vas a poner al abrir el panel)
4. Ejecutá **instalar.bat** de nuevo: muestra el último turno y las alertas que estarían activas (sin enviar) y crea la tarea programada **AlertasFusion** (cada 5 min).
5. Para probar el aviso: `py -3 alertas_fusion.py --enviar-ultimo`

## Comandos
- `--prueba` muestra el aviso del último turno y las alertas activas, sin enviar
- `--enviar-ultimo` reenvía el último turno por ntfy
- `--publicar` fuerza la actualización del panel
- Archivos locales: `historial.json`, `reglas.json` (copia de las alertas), log `alertas_fusion.log`

## Notas
- Los cambios de alertas hechos en el panel se aplican en la próxima revisión del agente (5 min como máximo).
- Si GitHub no responde, el agente sigue usando la última copia local de las alertas.
- Tocar un aviso de alerta abre el panel directo en la pestaña Alertas.
- El panel muestra en rojo si pasan más de 75 min sin datos nuevos (PC apagada o sin internet).
- La primera ejecución carga la última semana al panel sin mandar avisos de turno.

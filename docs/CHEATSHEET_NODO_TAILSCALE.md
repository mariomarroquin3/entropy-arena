# Cheatsheet: nodo regtest compartido por Tailscale

Solo para **regtest** (monedas sin valor). El nodo corre en tu laptop; los demás se conectan
con Sparrow por la IP de Tailscale. Comandos en PowerShell.

## 0. Una sola vez

1. Instala Tailscale e inicia sesión (`tailscale up` o el icono de la bandeja).
2. Tu IP de Tailscale (la que darás al equipo):

```powershell
tailscale ip -4
```

3. Compartir con el equipo (elige uno):
   - **Mismo tailnet:** invita a cada persona desde <https://login.tailscale.com/admin/users>.
   - **Solo tu laptop:** en <https://login.tailscale.com/admin/machines> → tu máquina → **Share…** → envía el enlace. Quien lo acepte ve tu nodo, no el resto de tu red.
4. Firewall de Windows (PowerShell **como administrador**), solo desde la red de Tailscale:

```powershell
New-NetFirewallRule -DisplayName "Bitcoin regtest RPC (Tailscale)" -Direction Inbound -Protocol TCP -LocalPort 18443 -RemoteAddress 100.64.0.0/10 -Action Allow
```

## 1. Encender el nodo (accesible por Tailscale)

Cambia `TU_IP_TS` por el resultado de `tailscale ip -4` y usa una contraseña propia, no `arena`.

```powershell
$ip = (tailscale ip -4).Trim()
& "$HOME\bitcoin-core\bin\bitcoind.exe" "-regtest" "-server=1" "-txindex=1" "-fallbackfee=0.0002" "-datadir=$HOME\regtest-data" "-rpcuser=arena" "-rpcpassword=CAMBIA_ESTA_CLAVE" "-rpcbind=127.0.0.1" "-rpcbind=$ip" "-rpcallowip=127.0.0.1" "-rpcallowip=100.64.0.0/10"
```

- Deja esa ventana abierta (o añade `-daemon` para segundo plano).
- `-rpcbind=127.0.0.1` sigue permitiendo tu propio `bitcoin-cli`; `-rpcbind=$ip` abre solo la interfaz de Tailscale, no la de tu Wi-Fi.
- `-rpcallowip=100.64.0.0/10` es el rango de Tailscale.

## 2. Verificar que está vivo

En otra ventana:

```powershell
$cli = "$HOME\bitcoin-core\bin\bitcoin-cli.exe"
$a = "-regtest","-rpcuser=arena","-rpcpassword=CAMBIA_ESTA_CLAVE","-datadir=$HOME\regtest-data"
& $cli @a getblockchaininfo          # "chain": "regtest"
& $cli @a loadwallet miner           # tras cada reinicio (si dice que ya está cargada, ok)
& $cli @a "-rpcwallet=miner" getbalance
```

Si el saldo es 0 (sin fondos para repartir):

```powershell
& $cli @a "-rpcwallet=miner" -generate 101
```

## 3. Lo que hace cada compañero (Sparrow)

**Preferences → Server → Bitcoin Core**

| Campo | Valor |
|---|---|
| URL | tu IP de Tailscale (`100.x.y.z`) |
| Port | `18443` |
| Authentication | User / Pass → `arena` / la clave que elegiste |

→ **Test Connection**: debe mostrar `Connected to … /Satoshi:…/` y la etiqueta **Regtest**.

Prueba desde otra máquina (Windows): `Test-NetConnection 100.x.y.z -Port 18443` → `TcpTestSucceeded : True`.

## 4. Fondear una wallet del equipo

```powershell
& $cli @a "-rpcwallet=miner" sendtoaddress <DIRECCION_RECEPCION_SPARROW> 1
& $cli @a "-rpcwallet=miner" -generate 1      # confirma (regtest no mina solo)
```

## 5. Apagar

```powershell
& $cli @a stop
```

Al volver a encender: pasos 1 → `loadwallet miner`. Los datos siguen en `$HOME\regtest-data`.

## Problemas típicos

| Síntoma | Causa / arreglo |
|---|---|
| Sparrow: *connection refused* / timeout | Firewall sin regla (paso 0.4), `-rpcbind` con IP errónea, o Tailscale desconectado en alguno de los dos |
| `403` / *forbidden* | Falta `-rpcallowip=100.64.0.0/10` |
| `401` / *unauthorized* | Usuario o clave distintos a los de `bitcoind` |
| `Requested wallet does not exist` | `-rpcwallet` debe ser una wallet **de Core** (`miner`), no la de Sparrow |
| `Specified data directory … does not exist` | Crea la carpeta: `New-Item -ItemType Directory $HOME\regtest-data` |
| Solo funciona desde tu equipo | Falta `-rpcbind=$ip` o la IP cambió (revisa `tailscale ip -4`) |
| Una compañera no ve tu IP | No aceptó la invitación / el share, o su Tailscale está apagado |

## Seguridad (regtest, pero igual)

- No abras `-rpcallowip=0.0.0.0/0` ni uses el puerto en Internet.
- No reutilices esa clave RPC en ningún otro lado; cámbiala si el nodo estuvo expuesto.
- Al terminar la entrega puedes borrar la regla del firewall:
  `Remove-NetFirewallRule -DisplayName "Bitcoin regtest RPC (Tailscale)"`.

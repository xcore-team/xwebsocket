# Intégration — xwebsocket

## 1. Déclarer l'extension dans `integration.yaml`

```yaml
services:
  extensions:
    websocket:
      module: extensions.xwebsocket.main:WsManager
      config:
        channel:
          - user
          - admin
          - broadcast
          - platform
```

Les noms de canaux sont libres. Un client qui tente de se connecter à un canal non déclaré reçoit un code `4003` et est déconnecté.

## 2. Exposer l'endpoint WebSocket depuis un plugin

```python
from fastapi import WebSocket

class MyPlugin(XCorePlugin):
    async def on_load(self):
        manager = self.get_service("ext.websocket")

        @self.app.websocket("/ws/{channel}")
        async def ws_endpoint(ws: WebSocket, channel: str):
            await manager.ws_endpoint(ws=ws, channel=channel)
```

Le client se connecte ensuite à `ws://localhost:8000/ws/user` en passant son JWT dans le header ou le cookie (selon la config XCore).

## 3. Broadcaster depuis n'importe quel plugin

```python
ws = self.get_service("ext.websocket")

await ws.broadcast(
    channel="user",
    event="SUBMISSION_UPDATE",
    data={"submission_id": "uuid", "status": "approved"},
)
```

Format du message reçu côté client :

```json
{
  "channel": "user",
  "action": "SUBMISSION_UPDATE",
  "payload": { "submission_id": "uuid", "status": "approved" },
  "id": null,
  "timestamp": "2026-05-22T10:00:00.000000"
}
```

## 4. Obtenir des statistiques

```python
info = await ws.info()
# {
#   "client_count": 3,
#   "channels": ["user", "admin", "broadcast", "platform"],
#   "client_ids": { "uuid1": {"sub": "42", "channel": "user"}, ... }
# }
```

## 5. Événements de présence

À chaque connexion/déconnexion d'un utilisateur authentifié, un événement `PRESENCE` est broadcasté automatiquement sur le canal :

```json
{ "action": "JOIN",  "userId": "42" }
{ "action": "LEAVE", "userId": "42" }
```

Les connexions anonymes (sans `sub` dans le JWT) sont refusées (`code 4401`) depuis la version 1.1.0.

## 6. Sécurité

- Authentification obligatoire par le backend d'authentification xcore : sans utilisateur valide → `code 4401`.
- Le canal `admin` exige la permission `admin:*` → sinon `code 4403`.
- Un canal non déclaré dans la config → fermeture immédiate (`code 4003`).
- Les clients morts sont détectés à chaque broadcast et retirés proprement.

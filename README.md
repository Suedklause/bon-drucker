# Bon-Drucker

Kleine Web-App, die verschlüsselte Nachrichten an einen Bondrucker zu Hause schickt.
Die Seite enthält keine Schlüssel; die Verbindung steckt nur im privaten Einrichtungs-Link.

Übertragung: MQTT über WebSocket (broker.hivemq.com), Inhalt AES-GCM-verschlüsselt.
`mqtt.min.js` ist [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.17.0 (MIT, siehe mqtt-LICENSE.md).

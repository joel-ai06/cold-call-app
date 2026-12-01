# Cold-Call-Simulator Webapp

Statische Webapp für den Cold-Call-Simulator. Das Backend läuft in n8n.

Nicht von Hand bearbeiten: Die Datei wird aus `cold-call/webapp.html` im Repo `joel-ai06/n8n-workflows` erzeugt und per `node cold-call/build.mjs deploy` hierher gepusht.

Enthält keine Geheimnisse. Grund für das externe Hosting: n8n liefert Webhook-HTML in einer Sandbox aus, in der Browser kein Mikrofon erlauben.

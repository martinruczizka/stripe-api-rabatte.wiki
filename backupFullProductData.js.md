1️⃣ Backup-Script → exportiert alles (Excel + JSON)
2️⃣ Restore-Script → stellt alles wieder her

Beides 100 % Stripe-API-konform und sicher (nur Lese- bzw. Schreib-Zugriff über offizielle Endpoints).

🧩 1. backupFullProductData.js

📍 legt zwei Dateien an:
backupFullProductData.xlsx
backupFullProductData.json

▶️ Ausführen
node src/backupFullProductData.js

Ergebnis:
📂 /workspaces/stripe-product-mapper/backupFullProductData.xlsx
mit allen Produkten, Preisen, Bildern, Beschreibungen und Platzhaltern für künftige Erweiterungen.
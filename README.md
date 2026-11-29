# Ninja Group — 3D Global Trading House (Redesign-Prototyp)

`index.html` direkt im Browser öffnen (Doppelklick genügt) oder über einen lokalen Server starten. Alle Bilder liegen lokal unter `assets/`.

## Designrichtung

**Obsidian · Warmes Elfenbein · Ninja-Karmesin · Champagner-Gold.**  
Ein ruhiger, hochwertiger B2B-Auftritt mit echten **3D-WebGL-Elementen** und flüssigen Animationen, der trotzdem angenehm lesbar und übersichtlich bleibt.

- **Hero (3D-WebGL-Globus via Three.js):** Interaktiver 3D-Globus mit den 9 Herkunftsmärkten, animierten Handelsrouten nach Dubai (Jebel Ali) und sanfter Maus-Parallax-Steuerung.
- **Katalog (3D-Tilt-Karten):** Produktkarten reagieren räumlich auf den Mauszeiger mit Lichtglanz-Effekt, Kategorie-Filter (**All products / FMCG / Commodities**), Spec-Modal (`i`) und Anfrage-Schublade.
- **Logistics 3D (Jebel Ali Hub):** Interaktives 3D-Cold-Chain-Modul (Three.js) mit Palettenstruktur und Orbit-Ring.
- **Archiv & Verlauf:** Horizontaler Scroll-Parallax-Streifen mit echten Fotos (`assets/`), animierte Kennzahlen und sanfte Scroll-Reveals.
- **Barrierefreiheit & Performance:** Respektiert `prefers-reduced-motion` und pausiert 3D-Canvas-Loops automatisch außerhalb des Sichtfelds.

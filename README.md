# VOXEL SURVIVAL

Jednoduchý hrateľný 3D voxelový prototyp vytvorený pomocou Three.js a Vite.

## Spustenie na počítači

1. Nainštaluj Node.js (LTS): https://nodejs.org/
2. Stiahni alebo naklonuj tento repozitár.
3. V priečinku projektu otvor terminál.
4. Spusti:

```bash
npm install
npm run dev
```

5. Otvor adresu, ktorú vypíše Vite (zvyčajne http://localhost:5173).

## Ovládanie

- WASD alebo šípky: pohyb
- Myš: rozhľad (klikni do hry)
- Space: skok
- Shift: rýchlejší pohyb
- Ľavé tlačidlo myši: vyťažiť blok
- Pravé tlačidlo myši: položiť blok
- 1–7 alebo koliesko myši: výber bloku
- ESC: uvoľniť myš

Na mobile použi joystick, potiahnutie pravej strany obrazovky a tlačidlá.

## Publikovanie cez GitHub Pages

Repozitár obsahuje workflow `.github/workflows/deploy.yml`. V GitHube otvor Settings → Pages a ako Build and deployment source vyber **GitHub Actions**. Po pushnutí do vetvy `main` sa aplikácia zostaví a publikuje.

## Poznámka

Toto je prvý hrateľný prototyp, nie kompletný Minecraft. Obsahuje procedurálny blokový terén, prvú osobu, základný pohyb, skákanie, ťaženie a pokladanie blokov a jednoduchý hotbar. Inventár s ukladaním, crafting, mobovia, plnohodnotný survival a multiplayer ešte treba doprogramovať.

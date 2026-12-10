# MARMO E ANIMA — Museo Virtuale 3D
### Una Mostra su Antonio Canova · 5 opere neoclassiche + un confronto moderno

---

## Come avviare il museo

GLTFLoader richiede un server HTTP — aprire `index.html` direttamente con `file://` bloccherà il caricamento dei modelli 3D per via delle restrizioni CORS.

**1. Apri una finestra del terminale nella cartella del progetto**

**2. Installa le dipendenze (una volta sola) e avvia il dev server Vite:**
```
npm install
npm run dev
```

**3. Apri nel browser:**
```
http://localhost:8080
```

In alternativa, senza npm: `python -m http.server 8080`, poi apri `http://localhost:8080`.

**Browser consigliato:** Chrome o Edge (desktop) — richiedono l'API Pointer Lock.

---

## Controlli

| Tasto | Azione |
|-------|--------|
| `W A S D` | Muoversi |
| `Mouse` | Guardare intorno |
| `Shift` (tenuto) | Correre |
| `E` | Aprire la scheda dell'opera vicina (o il pannello d'uscita, vicino alla porta) |
| `T` | Ispezione 3D dell'opera vicina |
| `R` | Esci dall'ispezione 3D |
| `F` | Schermo intero |
| `ESC` | Chiudere la scheda / sbloccare il mouse |
| `Click` sulla scena | Bloccare il mouse (pointer lock) |

---

## Opere e file modelli in `models/models_opt/`

| Opera | Autore e data | File |
|-------|---------------|------|
| Psiche ravvivata dal bacio di Amore | Antonio Canova, 1787–1793 | `psiche.glb` |
| Le Tre Grazie | Antonio Canova, 1812–1817 | `le_tre_grazie.glb` |
| Venere Italica | Antonio Canova, 1804–1812 | `venere_italica.glb` |
| Paolina Borghese come Venere vincitrice | Antonio Canova, 1804–1808 | `paolina.glb` |
| Ebe | Antonio Canova, 1796 (completata ~1799) | `ebe.glb` |
| Reclining Figure (confronto moderno) | Henry Moore, 1951 | `Reclining_Figure.glb` |

Il museo presenta 6 opere: 5 sculture neoclassiche di Canova e *Reclining Figure* di Henry Moore come confronto moderno. Tutti e 6 i modelli sono inclusi nel repository. Se un file non viene trovato, il museo non va in crash — mostra automaticamente un cilindro bianco al posto della scultura.

---

## Rigenerare un modello 3D

Per rigenerare una scultura da una foto (es. sostituire un modello esistente):

1. Usa [tripo3d.ai](https://tripo3d.ai) o [Hugging Face — TRELLIS](https://huggingface.co/spaces/JeffreyXiang/TRELLIS)
2. Esporta come **GLB** (compressione Draco consigliata)
3. Sostituisci il file corrispondente in `models/models_opt/`
4. Ricarica `http://localhost:8080`

---

## Struttura del progetto

```
marmo-e-anima/
├── index.html                          ← Tutta l'applicazione (JS + CSS + HTML)
├── README.md
├── DEVLOG.md
├── package.json                        ← Vite come dev server (`npm run dev`)
├── package-lock.json
├── Antonio-Canova-biografia-e-opere.jpg ← Retratto nella schermata d'ingresso
├── vendor/three/                       ← Three.js r128 + loader self-hosted (nessuna richiesta esterna)
├── statue_pics/
│   └── *.jpg                           ← Foto delle opere (tele dei pannelli)
└── models/
    └── models_opt/
        └── *.glb                       ← I 6 modelli delle sculture
```

---

## Stack tecnico

- **Three.js r128** — motore 3D WebGL, self-hosted in `vendor/three/` (zero richieste a CDN esterni)
- **GLTFLoader + DRACOLoader** — caricamento dei modelli GLB compressi con Draco, decoder self-hosted in `vendor/three/draco/`
- **Pointer Lock API** — controllo mouse in first-person
- **Canvas 2D API** — texture procedurali (pavimento a diamanti, soffitto a cassettoni, minimappa)
- **Vite 5** — solo dev server; a runtime zero dipendenze npm (vanilla HTML + JS)

---

*Tema: La Bellezza · Antonio Canova (1757–1822)*

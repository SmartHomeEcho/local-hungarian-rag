# 🇭🇺 Local Hungarian RAG Stack

> **Privát, Magyar Nyelvre Optimalizált, GPU-gyorsított AI Rendszer**
> *Teljesen lokális futtatás Docker konténerekben.*

A projekt célja egy **vállalati szintű, biztonságos AI asszisztens** létrehozása, amely képes magyar nyelvű dokumentumokat (PDF, DOCX) értelmezni, és azokra pontos, magyar nyelvű válaszokat adni anélkül, hogy az adatok elhagynák a saját szervert.

![Local RAG Architecture](https://img.shields.io/badge/Architecture-Local%20Docker%20Stack-blue)
![Langauge](https://img.shields.io/badge/Language-Hungarian%20%7C%20English-green)
![Privacy](https://img.shields.io/badge/Data%20Privacy-100%25%20Offline%20Capable-red)

---

## ✨ Fő Funkciók

* **🔒 Teljes Adatbiztonság:** Az adatok (dokumentumok, chatek) soha nem kerülnek felhőbe. Minden a saját gépeden fut.
* **🇭🇺 Magyar Optimalizálás:**
  * LLM: `OpenEuroLLM-Hungarian` (kiemelkedő magyar nyelvhelyesség).
  * Embedding: `paraphrase-multilingual-MiniLM-L12-v2` (pontos magyar keresés).
* **🚀 Modern Webes Felület:** Open WebUI alapú (ChatGPT-szerű élmény).
* **📚 RAG (Retrieval Augmented Generation):** Tölts fel céges szabályzatokat, szerződéseket és "beszélgess" velük.
* **🧩 Bővíthető (Pipelines):** Python plugin rendszer egyedi logikákhoz.

---

## 🏗️ Architektúra (Hogyan működik?)

A rendszer 4 "Legó kockából" (Docker konténerből) áll:

| Szolgáltatás | Port | Szerepkör | Leírás |
| :--- | :--- | :--- | :--- |
| **Ollama** | `11434` | **A "Motor"** | Ez futtatja az AI modelleket (LLM). Hozzáfér a GPU-hoz a gyorsaságért. |
| **Open WebUI** | `3000` | **A "Kormány"** | A grafikus felület a böngészőben. Ide töltesz fel fájlokat, itt chatelsz. |
| **ChromaDB** | `8000` | **A "Memória"** | Vektor adatbázis. Ide mentjük a dokumentumokat "számokká" alakítva. |
| **Pipelines** | `9099` | **A "Ragasztó"** | Python scriptek futtatása (pl. hálózati keresés, szűrés). |

**A folyamat:** `Te kérdezel` → `WebUI keres a ChromaDB-ben` → `Megtalálja a releváns szöveget` → `Ollama elolvassa` → `Válaszol`.

---

## 🛠️ Rendszer Követelmények

A zavartalan működéshez (GPU gyorsítás) ajánlott:

* **OS:** Windows 10/11 (WSL2-vel) vagy Linux.
* **Szoftver:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) + NVIDIA Driverek.
* **Hardver:** NVIDIA GPU (min. 6GB, ajánlott 8GB+ VRAM) + 16GB RAM.

---

## 🚀 Telepítés 5 Perc Alatt

### 1. Klónozás

Töltsd le a projektet:

```bash
git clone https://github.com/SmartHomeEcho/local-hungarian-rag.git
cd local-hungarian-rag
```

### 2. Indítás

Indítsd el a rendszert (ez letölti a komponenseket, kb. 5-10 perc):

```bash
docker compose up -d
```

### 3. Használat

Nyisd meg: **[http://localhost:3000](http://localhost:3000)**. Regisztrálj egy fiókot (az első lesz az Admin).

---

## ⚙️ Konfiguráció (KRITIKUS!)

Az alap telepítés "angolul gondolkodik". A magyar dokumentumok kezeléséhez **kötelező** elvégezni az alábbiakat:

### 1. Agy (LLM) Letöltése

Ez a modell generálja a szöveget.

1. Menj a **Settings** → **Models** menübe.
2. "Pull a model": Írd be: `jobautomation/OpenEuroLLM-Hungarian:latest`.
3. Kattints a letöltés ikonra.

### 2. Kereső Motor (Embedding)

Ez alakítja a szöveget számokká. A gyári angol modell rosszul érti a magyart.

1. Menj az **Admin Panel** → **Settings** → **Documents** menübe.
2. **Embedding Model** szekció:
   * Engine: `Hugging Face`
   * Model: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`
3. Mentsd el (**Save**).

### 3. Finomhangolás (Opcionális Profiknak)

Hogy a rendszer a kulcsszavakat és a jelentést is értse:

1. Ugyanitt (Documents menü) kapcsold be a **Hybrid Search**-öt.
2. Állítsd be a **Reranking Model**-t: `BAAI/bge-reranker-v2-m3`
3. Ez újrarendezi a találatokat fontosság szerint.

---

## 💡 Tippek: Mire jó a RAG?

Fontos megérteni a korlátokat:

✅ **Mire használd? (Keresés)**

* *"Mi a hibaüzenet a 4-es oldalon?"*
* *"Milyen dátum szerepel a szerződésben?"*
A rendszer kikeresi a releváns bekezdést és válaszol.

❌ **Mire NEM jó? (Elemzés)**

* *"Mennyi az átlag életkor az Excelben?"*
* *"Foglald össze az egész 500 oldalas könyvet!"*
A RAG csak darabolt részleteket lát, nem az egész fájlt egyszerre. (Adat elemzésre használd a *Code Execution* funkciót).

---

## ❓ Hibaelhárítás

* **Nem látom a Pipeline-okat:**
  * URL: `http://pipelines:9099`
  * API Key: `0p3n-w3bu1`
* **Lassú:** Ellenőrizd a Feladatkezelőben, hogy a GPU VRAM használat nő-e generálás közben. Ha nem, akkor a Docker nem látja a GPU-t.

---

## 📄 Licenc

MIT License

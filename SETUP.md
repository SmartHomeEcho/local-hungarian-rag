# Modern Self-Hosted RAG Setup Guide

Ez a dokumentum lépésről lépésre leírja a saját, privát AI rendszerünk (RAG) felépítését és beállítását. A cél egy olyan rendszer, ami képes a saját dokumentumaidból (PDF, Word, stb.) válaszolni, magyar nyelven is pontosan, GPU gyorsítással.

---

## ⚡ Gyors Összefoglaló (TL;DR)

**Ez egy privát "ChatGPT", ami a gépeden fut.**
Négy fő komponense van:

1. **Ollama (A Motor):** Az AI agya (LLM), ami a videókártyádat használja.
2. **Open WebUI (A Felület):** A chat ablak a böngészőben.
3. **ChromaDB (A Memória):** Itt tárolódnak a dokumentumaid "számokká" (vektorrá) alakítva, hogy a gép keresni tudjon bennük.
4. **Pipelines:** (Opcionális) Extra logika (pl. internetes keresés).

**Működés:**
Te Kérdezel -> **WebUI** keres a **ChromaDB**-ben -> Megtalálja a releváns szöveget -> **Ollama** elolvassa és válaszol belőle.

---

## 1. Architektúra: Mi miért kell?

A rendszerünk 4 fő "Legó kockából" (Docker konténerből) áll:

1. **Ollama (A Motor):** Ez futtatja az AI modelleket (LLM). Ő a "nyers erő", ami a szöveget generálja. Hozzáfér a videókártyádhoz (GPU) a gyorsaság miatt.
2. **Open WebUI (A Kormány):** Ez a grafikus felület, amit a böngészőben látsz (ChatGPT-szerű élmény).
3. **ChromaDB (A Memória):** Ide mentjük a dokumentumokat. De nem szövegként, hanem "számokként" (vektorokként).
    * *Technikai infó:* Az Open WebUI közvetlenül ebbe ír, amikor feltöltesz egy fájlt. Ha ezt a konténert törlöd, a tudásbázis elveszik.
4. **Pipelines (A Ragasztó):** Python kódokat futtat, ha extra logikát akarunk.
    * *Technikai infó:* Jelenleg opcionális (csak "ül" a háttérben). Ha később azt akarod, hogy pl. Google keresést is indítson a rendszer (Agentic RAG), akkor ide kell majd Python scripteket betölteni. Az alap doksi-olvasáshoz (RAG) még nem feltétlenül kell használni, ott a direkt kapcsolat (WebUI -> Ollama/Chroma) dolgozik.

---

## 2. Telepítés (Technikai alapok)

Előfeltétel: Docker Desktop telepítve és elindítva.

1. **Fájlok előkészítése:**
    Hozd létre a projekt mappában a `docker-compose.yml` fájlt a megfelelő tartalommal (lásd a projekt fájljait).

2. **Indítás:**
    Nyiss egy terminált (PowerShell) a mappában, és futtasd:

    ```powershell
    docker compose up -d
    ```

    *(Ez letölti a komponenseket - kb. 5-10 perc internettől függően).*

3. **Belépés:**
    Nyisd meg: [http://localhost:3000](http://localhost:3000)
    Regisztrálj egy fiókot (az első regisztráló lesz az Admin).

---

## 3. Konfiguráció (A "Lelkivilág" beállítása)

Az alap telepítés "angolul gondolkodik". Ahhoz, hogy a magyar dokumentumokat jól értse, át kell hangolnunk a kereső motort.

### A. Agy (LLM) Letöltése

Ez a modell fog válaszolni a kérdésekre.

1. Bal oldali menü: **Settings -> Models**.
2. "Pull a model from Ollama.com": Írd be: `jobautomation/OpenEuroLLM-Hungarian` (vagy sima `llama3.1`).
3. Nyomj a letöltés ikonra.

### B. Kereső Motor (Embedding) Beállítása (KRITIKUS!)

Ez a modell *nem beszél*, csak *olvas*. Ő alakítja a feltöltött doksikat számokká. A gyári modell (angol) rosszul érti a magyar ragozást, ezért cseréljük le.

1. Kattints a profilképedre -> **Admin Panel** (Adminisztrációs felület).
2. Menü: **Settings -> Documents** (Dokumentumok).
3. Görgess a **Beágyazás (Embedding)** részhez:
    * **Beágyazási modell motor:** Válts át `Hugging Face`-re (vagy SentenceTransformers).
    * **Beágyazási modell:** Írd be pontosan:
        `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`
    * Nyomj a **Letöltés** ikonra a sor végén.

### C. Finomhangolás (Hybrid Search & Reranking)

Hogy még precízebb legyen a találat (ne csak a szavak jelentését, hanem a kulcsszavakat is nézze):

1. Ugyanitt (Settings -> Documents), görgess a **Visszakeresés (Retrieval)** részhez.
2. **Hibrid keresés (Hybrid Search):** Kapcsold **BE**.
    * *Miért?* Így egyszerre keres kulcsszóra (mint a Google) és jelentésre (AI).
3. **Újrarangsoroló modell (Reranking):**
    * Másold be: `BAAI/bge-reranker-v2-m3`
    * Nyomj a Letöltés ikonra.
    * *Miért?* A "Hybrid" keresés talál pl. 20 lehetséges választ. A Reranker ("másodvélemény") átolvassa ezeket tüzetesen, és sorba rendezi őket fontosság szerint, hogy a Chatablakba csak a TOP 3-5 legrelevánsabb kerüljön.

**A végén ne felejts el a "Mentés" (Save) gombra kattintani!**

---

## 4. Használat

1. Hozz létre egy **Tudásbázist (Knowledge Base)** a főmenüben (Könyv ikon).
2. Töltsd fel a PDF-eket, Word fájlokat.
3. A chatben használd a `#` jelet a hivatkozáshoz (pl. `#szerzodesek`).

---

**Összefoglalva a folyamat:**
`Dokumentum` -> `Embedding Modell (Magyar)` -> `Vektortár (Chroma)` -> `Keresés (Hybrid)` -> `Reranking` -> `LLM (Válasz írása)` -> `TE`.

---

## 5. Mire jó a RAG (és mire nem)?

Fontos megérteni a korlátokat, hogy ne érjen csalódás.

### ✅ Mire használd? (Keresés)

A RAG arra való, hogy **megtaláljon egy tűt a szénakazalban**.

* *"Mi a hibaüzenet a 4-es oldalon?"*
* *"Hogyan kell beállítani a VPN-t a szabályzat szerint?"*
* *"Milyen dátum szerepel a 2023-as jelentésben?"*

Ilyenkor a rendszer kikeresi a releváns **bekezdést**, és abból válaszol.

### ❌ Mire NEM jó? (Elemzés / Statisztika)

A RAG **nem látja egyszerre az egész fájlt**. A dokumentumokat 1000 karakteres darabokra vágja (chunking). Ezért nem tud válaszolni az ilyen kérdésekre:

* *"Tedd sorrendbe az összes tranzakciót!"* (Nem látja az összeset).
* *"Mennyi az átlag életkor a CSV-ben?"* (Nem tud számolni).
* *"Foglald össze az egész 500 oldalas könyvet!"* (Csak részleteket lát).

### 💡 Megoldás elemzésre: Code Execution

Ha CSV-t vagy Excelt akarsz elemeztetni (pl. átlagolás, grafikon), akkor az Open WebUI-ban be kell kapcsolni a **"Code Execution Engine"** funkciót. Ekkor az AI nem "olvas", hanem **programkódot ír**, ami lefuttatja a számítást a fájlon. Ez egy másik működési mód.

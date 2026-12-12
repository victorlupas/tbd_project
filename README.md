# Proiect Tehnologii Big Data (TBD) – Analiza Yelp Open Dataset

* **Scenariu ales:** Red Pill – Programare (Construcția unui scenariu de utilizare a TBD)
* **Set de date:** P8 – Custom DataSet / Disertație (**Yelp Open Dataset**)
* **Stadiu curent:** Obiectivul 1 (O1) finalizat – Colectarea și pregătirea datelor pentru stocare

---

## 1. Arhitectura Generală a Soluției

Proiectul implementează un flux complet de procesare Big Data în cloud (utilizând exclusiv servicii gratuite / *Sandbox*), structurat pe cele trei obiective ale disciplinei:

```text
[Kaggle API / Yelp JSON (~8.5 GB)]
               │
               ▼  (Obiectivul 1: Colectare & Pregătire)
[Google Colab + Apache PySpark] ──► Curățare, deduplicare, normalizare schemă
               │
               ▼
[Fișiere Apache Parquet (Snappy)]
               │
               ▼  (Obiectivul 2: Stocare - în curs)
[Google BigQuery Sandbox] ────────► Tabele partiționate pe dată și clusterizate
               │
               ▼  (Obiectivul 3: Analiză & Vizualizare - planificat)
[BigQuery SQL / BigQuery ML + Looker Studio]
```

### Justificarea alegerii setului de date
**Yelp Open Dataset** prezintă caracteristici autentice de tip Big Data:
* **Volum:** Peste 8.5 GB de date brute necomprimate, incluzând ~7 milioane de recenzii, ~150.000 de locații comerciale și ~2 milioane de utilizatori.
* **Varietate:** Date semi-structurate în format JSON cu câmpuri imbricate neuniforme (`attributes`, `hours`), text liber pentru analiză NLP, coordonate geospațiale și serii temporale.

---

## 2. Obiectivul 1 (O1) – Colectarea și Pregătirea Datelor pentru Stocare

### 2.1. Colectarea datelor (Ingestia)
Ingestia automatizată a datelor brute a fost realizată în mediu cloud (**Google Colab**) prin intermediul **Kaggle API**, evitând limitările de stocare și memorie ale stației locale. Arhiva a fost dezarhivată într-o zonă de *landing* (`/content/raw/`), selectându-se cele trei entități principale pentru modelul analitic:
* `yelp_academic_dataset_business.json`
* `yelp_academic_dataset_review.json`
* `yelp_academic_dataset_user.json`

### 2.2. Procesarea și curățarea datelor cu Apache PySpark
Pentru transformarea datelor brute într-un format optimizat pentru stocare și interogare analitică s-a utilizat **Apache Spark (PySpark)** configurat cu compresie **Snappy**. Pipeline-ul execută următoarele operații:

1. **Validarea integrității și deduplicarea:**
   * Eliminarea înregistrărilor cu chei primare lipsă (`business_id`, `review_id`, `user_id`) sau câmpuri critice nule (`state`, `review_timestamp`).
   * Eliminarea înregistrărilor duplicate pe baza identificatorilor unici (`dropDuplicates`).
2. **Normalizarea tipurilor de date (compatibilitate Google BigQuery):**
   * Conversia șirurilor de caractere reprezentând momente de timp (`date`, `yelping_since`) în tipul standard `TIMESTAMP`.
   * Conversia explicită a atributelor numerice (`stars`, `latitude`, `longitude` în `DOUBLE`; `review_count`, `useful`, `funny`, `cool`, `fans` în `INT`).
3. **Tratarea datelor semi-structurate și nestructurate:**
   * Serializarea obiectelor imbricate din entitatea `business` (`attributes`, `hours`) în șiruri JSON valide (`attributes_json`, `hours_json`) folosind funcția `to_json()`, prevenind conflictele de schemă la importul în BigQuery.
   * Curățarea textului recenziilor prin eliminarea caracterelor *newline* și a spațiilor albe multiple (`regexp_replace`), pregătind coloana `clean_text` pentru analizele NLP din Obiectivul 3.
4. **Optimizarea pentru partiționare:**
   * Derivarea coloanelor `review_date` (`DATE`) și `review_year` (`INT`) din `review_timestamp` pentru a permite partiționarea fizică a datelor și reducerea costului/timpului de scanare la interogare.

### 2.3. Formatul de serializare ales: Apache Parquet + Snappy
Datele procesate au fost salvate în `/content/processed/` în format **Apache Parquet** cu compresie **Snappy** (iar entitatea `review` a fost partiționată după `review_year`). Alegerea formatului columnar oferă:
* Reducerea spațiului ocupat pe disc cu **~70–80%** față de JSON-ul brut (încadrându-se confortabil în limita gratuită de 10 GB a BigQuery Sandbox).
* Păstrarea metadatelor de schemă (tipuri stricte de date) pentru ingestie directă, fără erori de parsare.
* Citire selectivă pe coloane (*column pruning*) și compresie superioară pentru interogări analitice.

---

## 3. Rezultate Obținute la Obiectivul 1

*(Notă: Completează valorile exacte afișate de scriptul PySpark în consola Google Colab)*

| Entitate | Înregistrări brute (JSON) | Înregistrări curate (Parquet) | Dimensiune JSON brut | Dimensiune Parquet (Snappy) |
| :--- | :---: | :---: | :---: | :---: |
| **`business`** | ~150,346 | *completare după rulare* | ~113 MB | *completare după rulare* |
| **`review`** | ~6,990,280 | *completare după rulare* | ~5.0 GB | *completare după rulare* |
| **`user`** | ~1,987,897 | *completare după rulare* | ~3.1 GB | *completare după rulare* |

---

## 4. Structura Repository-ului

```text
├── o1_data_preparation.ipynb   # Notebook Google Colab cu pipeline-ul de ingestie și procesare PySpark (O1)
└── README.md                   # Documentația arhitecturii și a rezultatelor proiectului
```

---

## 5. Pașii Următori (Planificare O2 & O3)
* **Obiectivul 2 (Stocare):** Încărcarea fișierelor `.parquet` în **Google BigQuery Sandbox**, definirea tabelelor partiționate după `review_date` și clusterizate după `business_id` și `state`.
* **Obiectivul 3 (Analiză):** Analiză exploratorie SQL pe evoluția ratingurilor și a popularității pe categorii/state, aplicarea unui model de învățare automată (BigQuery ML / SparkML) și realizarea unui dashboard interactiv în Looker Studio.
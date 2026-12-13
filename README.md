# Proiect Tehnologii Big Data (TBD) – Analiza Yelp Open Dataset

* **Scenariu:** Red Pill – Programare | **Set de date:** P8 – Custom DataSet (**Yelp Open Dataset**)

## Obiectivul 1

Pentru acest proiect am ales **Yelp Open Dataset** (~8,5 GB date brute în format JSON semi-structurat: `business`, `review` și `user`), un set de date reprezentativ pentru ecosistemele Big Data prin volumul de aproximativ 7 milioane de recenzii și varietatea atributelor imbricate.

**1. Colectarea datelor:**
Achiziția datelor s-a realizat automatizat în **Google Colab** prin **Kaggle API**, evitând limitările laptopului personal și descărcând fișierele JSON brute într-o zonă temporară de *landing*.

**2. Pregătirea și curățarea datelor cu Apache PySpark:**
Am utilizat **PySpark** pentru procesarea distribuită a entităților și pregătirea lor pentru încărcarea ulterioară în **Google BigQuery**:
* **Validare și deduplicare:** Eliminarea înregistrărilor cu chei primare lipsă (`business_id`, `review_id`, `user_id`) și a duplicatelor.
* **Normalizare schemă:** Conversia datelor calendaristice în `TIMESTAMP`, serializarea obiectelor imbricate (`attributes`, `hours`) în șiruri JSON valide și curățarea spațiilor multiple din textul recenziilor (`clean_text`).
* **Optimizare stocare:** Derivarea coloanelor `review_date` și `review_year` și exportul datelor în format columnar **Apache Parquet (compresie Snappy)**, reducând dimensiunea pe disc cu ~75%.
* Datele curățate se află în folder-ul din Google Drive, care are link-ul aferent în fișierul `drive_link.txt`.

## Structura Repository-ului
* `o1_data_preparation.ipynb` – Notebook-ul PySpark pentru ingestia și preprocesarea datelor.


## Obiectivul 2: Stocarea datelor în Cloud (Star Schema în BigQuery)

Datele pregătite la O1 au fost încărcate în **Google BigQuery Sandbox** (dataset-ul `yelp_dw`, regiunea `EU`), organizate într-un model dimensional de tip **Star Schema** optimizat pentru interogări analitice:

| Tabelă BigQuery | Rol în schemă | Partiționare | Clusterizare | Volum / Detalii |
| :--- | :--- | :--- | :--- | :--- |
| **`yelp_dw.reviews`** | Tabelă de fapte (*Fact*) | **Integer Range** pe `review_year` (`2004–2025`, pas `1`) | `review_date`, `business_id`, `user_id` | **6.990.280** recenzii (`2005-02-16` $\rightarrow$ `2022-01-19`) |
| **`yelp_dw.businesses`** | Dimensiune (*Dimension*) | — | `state`, `city` | Locații, categorii, rating mediu și atribute JSON |
| **`yelp_dw.users`** | Dimensiune (*Dimension*) | — | — | Profiluri utilizatori, vechime și statistici de activitate |

### Decizii de optimizare a stocării
* **Compactare PyArrow la încărcare:** Cele 576 de fișiere Parquet mici rezultate din partiționarea Hive în Spark au fost agregate cu `pyarrow.dataset` în calupuri optime înainte de încărcarea în BigQuery.
* **Integer Range Partitioning vs. Time Partitioning:** Deoarece BigQuery Sandbox aplică o expirare automată de 60 de zile partițiilor temporale pe date istorice (2005–2022), s-a utilizat **Integer Range Partitioning** pe coloana `review_year`, păstrând datele active și asigurând *partition pruning* la filtrarea pe ani.
* **Clustering multi-coloană:** Sortarea fizică după `review_date`, `business_id` și `user_id` reduce semnificativ volumul de date scanat (*Bytes processed*) în operațiile `JOIN` dintre tabela de fapte și dimensiuni.

---

## Obiectivul 3: Scenarii de analiză *(În curs de implementare)*

* **Analiză Exploratorie (EDA):** Interogări analitice în BigQuery SQL cu funcții fereastră pentru evoluția ratingurilor, distribuția geografică și identificarea utilizatorilor foarte activi.
* **Machine Learning:** Antrenarea unui model predictiv în **BigQuery ML** (`CREATE MODEL`) pe datele din `yelp_dw`.
* **Vizualizare:** Dashboard interactiv în **Looker Studio** conectat nativ la tabelele din BigQuery.

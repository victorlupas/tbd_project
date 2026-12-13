# Proiect Tehnologii Big Data (TBD) – Analiza Yelp Open Dataset

* **Scenariu:** Red Pill – Programare | **Set de date:** P8 – Custom DataSet (**Yelp Open Dataset**)

## Obiectivul 1

Pentru acest proiect am ales **Yelp Open Dataset** (~8,5 GB date brute în format JSON semi-structurat: `business`, `review` și `user`), un set de date reprezentativ pentru ecosistemele Big Data prin volumul de aproximativ 7 milioane de recenzii și varietatea atributelor imbricate.

**1. Colectarea datelor (Ingestia):**
Achiziția datelor s-a realizat automatizat în **Google Colab** prin **Kaggle API**, evitând limitările laptopului personal și descărcând fișierele JSON brute într-o zonă temporară de *landing*.

**2. Pregătirea și curățarea datelor cu Apache PySpark:**
Am utilizat **PySpark** pentru procesarea distribuită a entităților și pregătirea lor pentru încărcarea ulterioară în **Google BigQuery**:
* **Validare și deduplicare:** Eliminarea înregistrărilor cu chei primare lipsă (`business_id`, `review_id`, `user_id`) și a duplicatelor.
* **Normalizare schemă:** Conversia datelor calendaristice în `TIMESTAMP`, serializarea obiectelor imbricate (`attributes`, `hours`) în șiruri JSON valide și curățarea spațiilor multiple din textul recenziilor (`clean_text`).
* **Optimizare stocare:** Derivarea coloanelor `review_date` și `review_year` și exportul datelor în format columnar **Apache Parquet (compresie Snappy)**, reducând dimensiunea pe disc cu ~75%.
* Datele curățate se află în folder-ul din Google Drive, care are link-ul aferent în fișierul `drive_link.txt`.

## Structura Repository-ului
* `o1_data_preparation.ipynb` – Notebook-ul PySpark pentru ingestia și preprocesarea datelor.

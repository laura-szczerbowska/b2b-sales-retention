<div align="right">
  <a href="./README.md">English</a> | <strong>Polski</strong>
</div>

# Analiza Retencji i Trendu Przychodów B2B (SQL & Power BI)

**Najważniejsze w projekcie:** logika biznesowa w SQL (CTE, `LAG()`), dynamika przychodów kwartał do kwartału, wczesne wykrywanie klientów zagrożonych odejściem, wykrycie klienta ze spadkiem przychodu o 83% między Q1 a Q4.

> **Uwaga dotycząca danych:** Wszystkie dane transakcyjne, nazwy kontrahentów oraz wartości finansowe wykorzystane w tym projekcie mają charakter syntetyczny i zostały wygenerowane wyłącznie na potrzeby demonstracyjne.


<br>


## Kontekst biznesowy i cel projektu

W relacjach handlowych B2B systematyczny spadek wartości zamówień rzadko następuje z dnia na dzień. Wczesne wykrycie ujemnej dynamiki pozwala zespołowi sprzedaży (Key Account Management) zareagować, zanim kontrahent całkowicie odejdzie do konkurencji (churn).

**Cel projektu:**
Zbudowanie potoku analitycznego łączącego bazę danych w stylu ERP z interaktywnym dashboardem operacyjno-zarządczym w Power BI. Rozwiązanie agreguje transakcje do poziomów kwartalnych, śledzi dynamikę przychodów kwartał do kwartału (QoQ) oraz segmentuje portfel klientów pod kątem ryzyka retencyjnego.


<br>


## Dashboard zarządczy Power BI (Executive Summary)

Raport umożliwia kadrze menedżerskiej natychmiastową identyfikację kontrahentów z grupy ryzyka (*At Risk Accounts*) oraz śledzenie zmian przychodu kwartał do kwartału i trendów kwartalnych:


<br>


<img width="1376" height="767" alt="dashboard" src="https://github.com/user-attachments/assets/5a00c5da-8adb-4e79-8416-2d36a905f3e2" />





<br>



### Kluczowe komponenty raportu:
- **Karty KPI:** Łączna liczba zamówień (15), przychód (837,00 tys. zł), liczba klientów zagrożonych (1 – Apex Solutions Ltd) oraz przychód zagrożony (20,00 tys. zł w Q4).
- **Wykres pierścieniowy (Revenue Share by Account):** Udział poszczególnych klientów w rocznym przychodzie.
- **Wykres słupkowy (QoQ Revenue Change % by Account, Q4 2025):** Zmiana przychodu względem poprzedniego kwartału, spadki wyróżnione na czerwono.
- **Wykres liniowy (Quarterly Revenue Trend by Key Account):** Przychód poszczególnych klientów w kwartałach Q1–Q4 2025.
- **Tabela szczegółowa:** Przychód kwartalny, przychód z poprzedniego kwartału, zmiana % oraz status, z wyróżnieniem `Decline` na czerwono.
- **Interaktywny slicer (Choose company name...):** Filtrowanie wszystkich wizualizacji według klienta.


<br>

### Architektura systemu i przepływ danych


```text
1. Schemat Bazy Danych i Zasilenie Danych (01_schema_and_data.sql)
   ├── DDL: Utworzenie tabel relacyjnych (customers, orders z kluczami PK/FK)
   └── Dane testowe (Seed): Syntetyczne rekordy transakcyjne z zaplanowanymi wzorcami zachowań klientów
       │
       ▼
2. Warstwa Analityczna i Transformacji SQL (02_sales_trend_report.sql)
   ├── Relacja i filtrowanie: Segment strategiczny 'Key Account' oraz status 'Completed'
   ├── Normalizacja czasu: Zaokrąglenie do granic kwartałów za pomocą DATE_TRUNC()
   ├── Analiza szeregu czasowego: Funkcja okna LAG() OVER (PARTITION BY customer_id ORDER BY kwartał)
   └── Kategoryzacja kondycji kont: Logika CASE WHEN ('Decline', 'Growth or Stable', 'New Period')
       │
       ▼
3. Warstwa Raportowa Power BI (b2b_revenue_retention_dashboard.pbix)
   ├── Kafelki alertowe KPI: Liczba kont zagrożonych odejściem ('At Risk Accounts') i Przychód
   ├── Analiza trendu: Wykres liniowy dynamiki sprzedaży kwartał do kwartału (FY2025)
   └── Macierz kondycji kont: Formatowanie warunkowe statusów z dynamicznym filtrowaniem klientów
```


<br>


## Architektura rozwiązania i warstwa SQL

Zgodnie z zasadą *Database First*, złożone kalkulacje okresowe i logiczne flagowanie trendów zostały zrealizowane bezpośrednio w zapytaniu SQL, odciążając silnik Power BI. W DAX powstały jedynie miary KPI (zmiana QoQ %, liczba klientów zagrożonych, przychód zagrożony).

### Zastosowane techniki SQL:
1. **Common Table Expressions (CTE):** Dwuetapowa transformacja danych: najpierw agregacja kwartalna, następnie analiza szeregów czasowych.
2. **Normalizacja dat (`DATE_TRUNC`):** Ujednolicenie precyzyjnych sygnatur czasowych zamówień do pierwszego dnia kwartału.
3. **Funkcje okna (`LAG() OVER (...)`):** Odczytanie wartości przychodu z poprzedniego kwartału per klient bez konieczności kosztownych złączeń własnych (`SELF JOIN`).
4. **Logika warunkowa (`CASE WHEN`):** Klasyfikacja statusu kontraktu (`New Period`, `Decline`, `Growth or Stable`).


<br>


```sql
WITH quarterly_summary AS (
    SELECT
        c.customer_id,
        c.company_name,
-- Sprowadzenie daty zamówienia do pierwszego dnia kwartału
        DATE_TRUNC('quarter', o.order_date) AS order_quarter,
        SUM(o.net_amount) AS quarterly_revenue,
        COUNT(o.order_id) AS total_orders,
-- Pobranie przychodu z poprzedniego kwartału per klient (funkcja okna)
        LAG(SUM(o.net_amount), 1) OVER (
            PARTITION BY c.customer_id 
            ORDER BY DATE_TRUNC('quarter', o.order_date) ASC
        ) AS previous_quarter_revenue
		
    FROM customers c
    INNER JOIN orders o 
        ON c.customer_id = o.customer_id
-- Zawężenie do strategicznych kontrahentów i zrealizowanych transakcji
    WHERE c.segment ='Key Account'
      AND o.status = 'Completed'
    GROUP BY
        c.customer_id,
        c.company_name,
        DATE_TRUNC('quarter', o.order_date)
)
SELECT
    company_name,
    order_quarter,
    total_orders,
    quarterly_revenue,
    previous_quarter_revenue,
-- Klasyfikacja dynamiki sprzedaży
    CASE
        WHEN previous_quarter_revenue IS NULL THEN 'New Period'
        WHEN quarterly_revenue < previous_quarter_revenue THEN 'Decline'
        ELSE 'Growth or Stable'
    END AS revenue_trend
	
FROM quarterly_summary
ORDER BY 
    company_name ASC, 
    order_quarter ASC;

```


<br>


## Zestawienie danych wynikowych

Model przetwarza pełen rok obrotowy 2025 dla 4 kluczowych kontrahentów:

| Nazwa firmy | Kwartał zamówienia | Liczba zamówień | Przychód kwartalny | Poprzedni kwartał | Status trendu |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Apex Solutions Ltd** | 2025-01-01 | 2 | 120 000,00 zł | *NULL* | `New Period` |
| **Apex Solutions Ltd** | 2025-04-01 | 1 | 50 000,00 zł | 120 000,00 zł | `Decline`|
| **Apex Solutions Ltd** | 2025-07-01 | 1 | 30 000,00 zł | 50 000,00 zł | `Decline` |
| **Apex Solutions Ltd** | 2025-10-01 | 1 | 20 000,00 zł | 30 000,00 zł | `Decline` |
| **Vanguard Retail Inc** | 2025-01-01 | 1 | 25 000,00 zł | *NULL* | `New Period` |
| **Vanguard Retail Inc** | 2025-04-01 | 1 | 70 000,00 zł | 25 000,00 zł | `Growth or Stable` |
| **Vanguard Retail Inc** | 2025-07-01 | 1 | 85 000,00 zł | 70 000,00 zł | `Growth or Stable`|
| **Vanguard Retail Inc** | 2025-10-01 | 1 | 110 000,00 zł | 85 000,00 zł | `Growth or Stable`|
| **Nordic Logistics AS** | 2025-01-01 | 1 | 60 000,00 zł | *NULL* | `New Period`|
| **Nordic Logistics AS** | 2025-04-01 | 1 | 62 000,00 zł | 60 000,00 zł | `Growth or Stable` |
| **Nordic Logistics AS** | 2025-07-01 | 1 | 40 000,00 zł | 62 000,00 zł | `Decline` |
| **Nordic Logistics AS** | 2025-10-01 | 1 | 65 000,00 zł | 40 000,00 zł | `Growth or Stable` |
| **Syllable Tech Sp. z o.o.** | 2025-07-01 | 1 | 45 000,00 zł | *NULL* | `New Period` |
| **Syllable Tech Sp. z o.o.** | 2025-10-01 | 1 | 55 000,00 zł | 45 000,00 zł | `Growth or Stable` |


<br>


## Wnioski analityczne i rekomendacje biznesowe

1. **Pilny alert retencyjny (Apex Solutions Ltd):**
   - Klient generował w Q1 największy pojedynczy przychód (120 tys. zł).
   - W kolejnych kwartałach nastąpił stały spadek: 50 tys. $\to$ 30 tys. $\to$ 20 tys. zł (łącznie -83,3% między Q1 a Q4).
   - **Rekomendacja:** Zorganizowanie bezpośredniego spotkania na szczeblu dyrektorskim w celu weryfikacji przyczyn niezadowolenia (jakość obsługi, pricing, konkurencja).


<br>

	 
<img width="1377" height="772" alt="dashboard_2" src="https://github.com/user-attachments/assets/0c023c20-246f-4fe7-aa29-732c44e92b5c" />





<br>



2. **Główny motor wzrostu (Vanguard Retail Inc):**
   - Skalowanie współpracy z poziomu 25 tys. zł w Q1 do 110 tys. zł w Q4 (+340% między Q1 a Q4).
   - **Rekomendacja:** Objęcie klienta dedykowanym programem partnerskim i zaoferowanie kontraktu długoterminowego.

3. **Sezonowość vs. stabilizacja (Nordic Logistics AS):**
   - Spadek w Q3 (do 40 tys. zł) miał charakter przejściowy; w Q4 nastąpiło odbicie do 65 tys. zł.
   - **Rekomendacja:** Wprowadzenie promocji kwartalnych łagodzących spadki popytu w okresie wakacyjnym.

4. **Ekspansja nowego kontrahenta (Syllable Tech Sp. z o.o.):**
   - Pozyskanie klienta w Q3 (45 tys. zł) i natychmiastowy wzrost w Q4 (55 tys. zł).
   - **Rekomendacja:** Przygotowanie dedykowanej oferty cross-sellingowej na nadchodzący rok obrotowy.


<br>


## Struktura repozytorium

```text
b2b-sales-retention/
├── sql/
│   ├── 01_schema_and_data.sql        # Schemat tabel DDL oraz zasilenie danymi testowymi
│   └── 02_sales_trend_report.sql     # Zapytanie analityczne z CTE, LAG() i logiką statusów
├── b2b_revenue_retention_dashboard.pbix   # Raport Power BI z gotowym modelem danych
├── README.md
└── README.pl.md
```


<br>


## Jak uruchomić i odtworzyć projekt

### Wymagania wstępne:
- Zainstalowanie programu **Power BI Desktop**.
- Opcjonalnie: silnik bazy danych (PostgreSQL).

---

Sklonowanie repozytorium na dysk lokalny:
```
git clone https://github.com/laura-szczerbowska/b2b-sales-retention.git
cd b2b-sales-retention
```

Uruchomienie dashboardu Power BI
```
Otwórz plik b2b_revenue_retention_dashboard.pbix bezpośrednio w programie Power BI Desktop.
Plik posiada osadzony model danych - raport jest od razu w pełni interaktywny (filtry, slicery).
```

Weryfikacja zapytania SQL
```
Uruchom sql/01_schema_and_data.sql (tabele i dane), a następnie sql/02_sales_trend_report.sql.
Zapytanie zawiera pełną logikę agregacji, funkcję okna LAG() oraz kategoryzację statusów za pomocą CASE WHEN.
```


<br>


## Stos technologiczny
- **Baza danych / Język zapytań:** PostgreSQL (Window Functions, CTEs, Aggregations)
- **Business Intelligence & Wizualizacja:** Power BI Desktop (`b2b_revenue_retention_dashboard.pbix`)
- **Modelowanie i transformacja:** SQL View / Power Query ETL
- **Repozytorium & Wersjonowanie:** Git / GitHub

# Cookie Shop Sales Analysis — Data from 2024

A portfolio project built around a real conversation.

A friend of mine runs a cookie shop in Beylikduzu, Istanbul. When I visited,
he asked what I do for a living. I told him I help businesses make sense of
their data — collect it, analyze it, and turn it into a direction. He said
he did not really understand what that meant.

So I asked for his sales records.

This project is the result. A full year of sales data, analyzed in Python,
with the goal of answering the questions a small business owner actually
needs answered — not just the ones that look good in a notebook.

---

## Business Questions

- Which days and months generate the most revenue?
- Which products are driving the business, and which are dead weight?
- Do Turkish public holidays actually move the needle on sales?
- Are the discounts he runs on slow days helping or hurting?
- What should he do differently in 2025?

---

## Dataset

The dataset is simulated but built to reflect realistic patterns for a
cookie shop in Istanbul — seasonal spikes around Ramazan Bayrami and Kurban
Bayrami, a summer dip, a December surge, and weekend vs weekday behavior
consistent with a residential district like Beylikduzu.

All column names and values are in Turkish, reflecting how this data would
actually exist in a real local business context.

| Column | Description |
|---|---|
| tarih | Date |
| gun | Day of the week |
| ay | Month |
| hafta_sonu_mu | Whether it is a weekend |
| resmi_tatil_mi | Whether it is a public holiday |
| urun_adi | Product name |
| kategori | Category (Kurabiye / Hediye Seti) |
| satilan_adet | Units sold |
| birim_fiyat_tl | Unit price in Turkish Lira |
| indirim_yuzde | Discount percentage applied |
| ciro_tl | Revenue in Turkish Lira |

---

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Google Colab

---

## How to Run

1. Open `kurabiye_satis_analizi.ipynb` in Google Colab
2. Drag `kurabiye_satis_2024.csv` into the Files panel on the left sidebar
3. Run the cells from top to bottom

---

## About

I am Ilker, a business and data analyst based in Istanbul. I work with
businesses to collect, structure, and interpret their data  and translate
it into decisions they can actually act on.

[LinkedIn](https://www.linkedin.com/in/ilker-t%C3%BCrker/) |
[Medium](https://medium.com/@ilker.turker)

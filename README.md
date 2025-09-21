# 📡 Wi-Fi Wordlists

A curated collection of wordlists based on **common Wi-Fi password patterns**.  
Focus: years, birthdays, and calendar-based combinations — the patterns most people still use today.

> ⚠️ **Disclaimer**: These lists are for educational and security testing purposes **only**.  
> Use them exclusively on networks you own or have explicit permission to audit.  
> Unauthorized access is illegal.

---

## 📂 Available Wordlists

- **`years_wordlist.txt`**  
  All two-year combinations between 1950 and 2050.  
  Example: `19501950`, `19501960`, `20002050`

- **`ddmmyyyy.txt`**  
  Dates in `day-month-year` format.  
  Example: `01011950`

- **`mmddyyyy.txt`**  
  Dates in `month-day-year` format.  
  Example: `01011950`

- **`yyyymmdd.txt`**  
  Dates in `year-month-day` format.  
  Example: `19500101`

- **`yyyyddmm.txt`**  
  Dates in `year-day-month` format.  
  Example: `19500101`

---

## 📊 Stats

| File              | Entries |
|-------------------|---------|
| years_wordlist.txt | 10,201 |
| ddmmyyyy.txt      | 36,525 |
| mmddyyyy.txt      | 36,525 |
| yyyymmdd.txt      | 36,525 |
| yyyyddmm.txt      | 36,525 |
| **Total**         | **152,301** |

---

## 🚀 Usage

You can feed these lists into any Wi-Fi auditing tool (e.g., `aircrack-ng`, `hashcat`, `pyrit`) or custom scripts.

Example with **aircrack-ng**:

```bash
aircrack-ng -w ddmmyyyy.txt -b <BSSID> capture.cap

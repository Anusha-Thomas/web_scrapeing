# 📌 Social Media Web Scraper  

A simple **Python web scraping project** that extracts social media posts from an HTML file using **BeautifulSoup** and saves them into a **CSV file** for further analysis.  

---

## 🚀 Features  
- Parses a local **HTML file** (`social_media.html`).  
- Extracts:  
  - 👤 **Username**  
  - 📝 **Post content**  
  - ⏰ **Timestamp**  
- Exports all extracted posts into a **CSV file** (`social_media_posts.csv`).  

---

## 📂 Project Structure  
```
.
├── webscrape.py              # Main scraper script
├── social_media.html         # Sample HTML file with posts
├── social_media_posts.csv    # Output CSV file
└── README.md                 # Project documentation
```

---

## ⚙️ How It Works  
1. **Load HTML** → `load_html()` reads the file.  
2. **Extract posts** → `extract_posts()` finds `div.post` elements and extracts username, content, and timestamp.  
3. **Save to CSV** → `save_posts_to_csv()` writes extracted posts into `social_media_posts.csv`.  
4. **Run main()** → The script executes and prints a success message.  

---

## ▶️ Usage  

Run the script in your terminal:  
```bash
python webscrape.py
```

Example Output:  
```
Social Media Scraper
Posts saved to social_media_posts.csv
```

---

## 📊 Example CSV Output  

| username | content               | timestamp        |
|----------|-----------------------|------------------|
| Alice    | Loving this platform! | 2025-09-04 10:00 |
| Bob      | Great day today!      | 2025-09-04 11:30 |

---

## 🛠️ Requirements  
- Python 3.x  
- [BeautifulSoup4](https://pypi.org/project/beautifulsoup4/)  

Install dependencies:  
```bash
pip install beautifulsoup4
```

---

## 📖 Future Improvements  
- Scrape directly from live websites.  
- Add sentiment analysis on posts.  
- Store results in a database (SQLite/MySQL).  

  

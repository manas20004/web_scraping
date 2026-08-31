# web_scraping
"""
Task 1: Web Scraping
---------------------
Ye script Python ke BeautifulSoup library ka use karke kisi bhi public
website se data extract karta hai aur usse ek CSV file mein save karta hai
(custom dataset banane ke liye).

Requirements (install karne ke liye terminal mein chalao):
    pip install requests beautifulsoup4 pandas
"""

import requests
from bs4 import BeautifulSoup
import pandas as pd
import time


def scrape_website(url, headers=None):
    """
    Website ka HTML fetch karta hai aur BeautifulSoup object return karta hai.
    """
    if headers is None:
        headers = {
            "User-Agent": (
                "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
                "AppleWebKit/537.36 (KHTML, like Gecko) "
                "Chrome/120.0 Safari/537.36"
            )
        }

    response = requests.get(url, headers=headers, timeout=10)
    response.raise_for_status()  # error aane par exception raise karega

    soup = BeautifulSoup(response.text, "html.parser")
    return soup


def extract_data(soup):
    """
    Ye function books.toscrape.com (practice/test site) ke
    HTML structure ke hisaab se data extract karta hai.

    Agar kal koi aur website scrape karni ho, to yaha ke
    tags/classes us site ke actual HTML ke hisaab se badalne honge
    (browser mein right-click -> Inspect karke check karo).
    """
    data = []

    items = soup.find_all("article", class_="product_pod")

    for item in items:
        title_tag = item.find("h3").find("a")
        price_tag = item.find("p", class_="price_color")
        stock_tag = item.find("p", class_="instock availability")

        title = title_tag["title"] if title_tag else None
        price = price_tag.get_text(strip=True) if price_tag else None
        stock = stock_tag.get_text(strip=True) if stock_tag else None
        link = title_tag["href"] if title_tag else None

        data.append({
            "title": title,
            "price": price,
            "stock": stock,
            "link": link
        })

    return data


def save_to_csv(data, filename="scraped_data.csv"):
    """
    Extracted data ko CSV file mein save karta hai (custom dataset).
    """
    df = pd.DataFrame(data)
    df.to_csv(filename, index=False, encoding="utf-8-sig")
    print(f"✅ Data saved to {filename} ({len(df)} rows)")


def scrape_multiple_pages(base_url, num_pages=1, page_param="page"):
    """
    Agar site pagination use karti hai (page 1, page 2, ...),
    to multiple pages se data collect karne ke liye ye function use karo.
    """
    all_data = []

    for page in range(1, num_pages + 1):
        url = f"{base_url}?{page_param}={page}"
        print(f"Scraping page {page}: {url}")

        soup = scrape_website(url)
        page_data = extract_data(soup)
        all_data.extend(page_data)

        time.sleep(1)  # server par load kam karne ke liye delay

    return all_data


if __name__ == "__main__":
    # ---- YAHA APNA TARGET URL DAALO ----
    TARGET_URL = "https://books.toscrape.com/"

    print("Scraping shuru ho raha hai...")
    soup = scrape_website(TARGET_URL)
    data = extract_data(soup)

    if data:
        save_to_csv(data, "scraped_data.csv")
    else:
        print("⚠️ Koi data nahi mila. Selectors check karo (find_all/find tags).")

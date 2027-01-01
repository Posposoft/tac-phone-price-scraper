### TAC Code Phone Price Web Scraper

# Intro
TAC codes are 8 digit codes used to identify a phone's make and model. These 8 digits are the first of 15 digits in the phone's IMEI. Given any 8-digit input, this application scrapes pricing information and other data from 5 Canadian websites, and displays it on 
a PyQt GUI application. As IMEI checker API's are much more common then TAC checker API's, the first question is how can we get a valid IMEI from a given TAC code?


# Tac Mapper
Using Luhn's algorithm (source: https://sndeep.info/en/tools/checksum_calculator), we can calculate the last digit of the IMEI, known as the checksum. Therefore, by appending the same 6 digits to the TAC, then calculating the checksum, we can always obtain a valid
IMEI and use an IMEI checker to obtain the common phone name. The IMEI checker api used in this application is: https://alpha.imeicheck.com/api

# Web Scraper
Scrapes data from Amazon, Ebay, Bestbuy, Canada Computers and Walmart. Finds prices, names, conditions, sellers, and product links. Uses playwright to access pages and selectolax to parse HTML. Data is processed to remove bad products.

# Running
The app runs from source and needs Python 3.12:

```
pip install -r requirements.txt
python -m playwright install firefox
python gui.py
```

<b>Note: </b>Playwright's Firefox browser must be installed on your computer to use this application, which is what the second command does.

If a website blocks the scraper or changes its layout, the app still shows the results from the other websites.

# How to Use
Simply input a TAC and wait for the scraper to complete. Once the data is collected, you may order it by clicking the column headers. Single clicks on any cell copies the text to your clipboard, and double clicks on link cells open the link in your browser.  


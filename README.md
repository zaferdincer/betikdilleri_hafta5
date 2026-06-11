 Sinif = [
    [{"isim":"Muhammed",
    "Yas":19,
    "Adr":"istanbul"},
    {
    "isim":"Yusuf",
    "Yas":20,
    "Adr":"istanbul"}
    ],
    [{"isim":"Arda",
    "Yas":19,
    "Adr":"istanbul"},
    {"isim":"Mahmut",
    "Yas":20,
    "Adr":"istanbul"}]
    ]

for masa in Sinif:
    for ogr in masa:
        print(ogr)


-----------------------

import requests
from bs4 import BeautifulSoup
from milli import *

x = "https://www.milligazete.com.tr/arsiv/2021-07-26"
get_url(x)


import requests
from bs4 import BeautifulSoup


def get_url(url):
    r = requests.get(url)
    soup = BeautifulSoup(r.content, "html.parser")
    list2 = soup.find_all("div", {"class":"col-lg-6"})
    for i in list2:
        for link in i.findAll("a"):
            my_link = link.get("href")
            yeni_link = '{}{}'.format('https://www.milligazete.com.tr', my_link)
            print(yeni_link)
            with open('mami2.txt', "a", encoding="utf-8") as file:
                file.write(yeni_link)


def get_content():
                    

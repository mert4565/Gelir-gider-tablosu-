# Gelir-gider-tablosu-  gelirler = []
giderler = []

def gelir_ekle(miktar):
    gelirler.append(miktar)

def gider_ekle(miktar):
    giderler.append(miktar)

def bakiye_hesapla():
    return sum(gelirler) - sum(giderler)

while True:
    print("\n1-Gelir ekle")
    print("2-Gider ekle")
    print("3-Bakiye göster")
    print("4-Çıkış")

    secim = input("Seçim: ")

    if secim == "1":
        miktar = float(input("Gelir miktarı: "))
        gelir_ekle(miktar)

    elif secim == "2":
        miktar = float(input("Gider miktarı: "))
        gider_ekle(miktar)

    elif secim == "3":
        print("Bakiye:", bakiye_hesapla())

    elif secim == "4":
        break

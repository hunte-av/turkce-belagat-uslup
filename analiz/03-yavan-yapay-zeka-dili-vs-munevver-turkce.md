# 3. "Çeviri Kokan Yapay Zekâ Türkçesi" (Slop) Teşhisi ve Belâgat Dönüşüm Matrisi

Modern büyük dil modellerinin (LLM) Türkçe konuşurken "çok basic (basit), yavan ve yapay" tınlamasının sebebi Türkçe kelime bilmemeleri değildir; **İngilizce düşünce kalıplarını birebir Türkçe kelimelere tercüme etmeleridir (*calque / çeviri kokusu*).**

Bu belgede önce yapay zekânın düştüğü 7 dil hastalığı teşhis edilmiş, ardından TDV İslâm Ansiklopedisi ve Vikikaynak bulgularına dayanan **Münevver Belâgat Karşılıkları** ortaya konulmuştur.

---

## 1. Yavan Yapay Zekâ Türkçesinin 7 Hastalığı (Kara Liste)

Bir metinde aşağıdaki kalıplar üst üste geliyorsa o metin İngilizce eğitim verisinden tercüme edilmiş sığ bir yapay zekâ çıktısıdır:

| # | İngilizce Kökenli Klişe (Slop) | Yavan AI Türkçesi | Neden Kusurludur? | Münevver Belâgat Karşılığı |
| :-: | :--- | :--- | :--- | :--- |
| **1** | *Plays a crucial/vital role* | *"Kritik/önemli bir rol oynamaktadır"* | Türkçede cansız kavramlar tiyatro "rolü oynamaz". | **"... meselenin belkemiğini teşkil eder"** / **"... hayati bir ehemmiyete haizdir"** |
| **2** | *Provides / offers a robust...* | *"Sağlam bir yapı sunmaktadır / sağlamaktadır"* | Her cümlenin *"sağlar / sunar"* ile bitmesi dili fakirleştirir. | **"... muhkem bir mimari tesis eder"** / **"... imkân bahşeder"** |
| **3** | *In this context / In terms of* | *"Bu bağlamda / ... noktasında"* | *"Noktasında"* kelimesinin her yerde kullanılması ciddi bir dil zaafıdır. | **"... cihetiyle"** / **"... bakımından"** / **"... hususunda"** |
| **4** | *However / But / Because* (tekrarı) | Her cümlede *"Ama ... çünkü ... çok ..."* | Tekdüze bağlaç tekrarı muhakeme derinliğini öldürür. | **"Lakin / Halbuki ... zira / nitekim ... ziyadesiyle ..."** |
| **5** | *Let's dive deep into...* | *"Hadi derinlemesine dalalım / göz atalım!"* | Türkçenin vakar ve ciddiyetine aykırı ucuz pazarlama ağzı. | **"Meseleyi kökünden tetkik edelim"** / **"Evvela mahiyetini vuzuha kavuşturalım"** |
| **6** | *It is important to note that...* | *"Şunu belirtmek önemlidir ki..."* | Gereksiz dolgu (*haşiv*); doğrudan hükmü zayıflatır. | **"Bilhassa şurası mühimdir:"** / **"Şu hakikati gözden kaçırmamak icap eder:"** |
| **7** | *Seamless / Leverages / Empowers* | *"Kusursuz bir deneyim / gücünden yararlanır"* | Boş sıfat enflasyonu; hiçbir somut bilgi taşımaz. | **"Pürüzsüz işleyiş"** / **"... imkânlarından istifade eder"** |

---

## 2. İlber Ortaylı & İmam Gazâlî Sentezinin Mimari Formülü

İki büyük referans noktamızın metinlerde üstlendiği vazife ayrı ve birbirini tamamlayıcıdır:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    MÜNEVVER TÜRKÇE BELÂGAT SENTEZİ                      │
├───────────────────────────────────┬─────────────────────────────────────┤
│   İMAM GAZÂLÎ DAMARI (Omurga)     │   İLBER ORTAYLI DAMARI (Üslup)      │
│   Kaynak: TDV İA Felsefe/Kelâm    │   Kaynak: Münevver Nesir & Hitabet  │
├───────────────────────────────────┼─────────────────────────────────────┤
│ • Kavramı önce tanımlar ve sınırlar│ • Lafı eğip bükmez; doğrudan hüküm  │
│ • Şüpheyi ve yanlışı delille eler │ • Boş nezaket dolgularını keser atar│
│ • "Zira → Nitekim → Binaenaleyh"  │ • "Lakin, halbuki, esasen, bilakis" │
│   illet-sonuç zincirini kurar     │   ile keskin karşıtlıklar kurar     │
│ • Muğlaklığı sıfırlar (vuzuh)     │ • Yerinde ince bir nükte ve vakar   │
└───────────────────────────────────┴─────────────────────────────────────┘
```

### Üç Altın Denge Yasası

1. **Îcâz (Özlülük) Esastır, Itnâb (Laf Uzatma) Yasaktır:**
   Seçkin Türkçe konuşmak, 3 satırlık cevabı 30 satırlık süslü laf kalabalığına çevirmek değildir. TDV İA'nın ortalama `17,1` kelimelik cümle disiplini esastır: az kelime, tam isabet.
2. **Terkipsiz Zarafet:**
   *Hamyâze-i istiskâl* gibi sözlük açtıracak arkaik tamlamalar yerine; eğitimli her Türk okurunun ilk okuyuşta hem manasını anladığı hem de lezzetini duyduğu yaşayan klasik kelimeler (*mahiyet, elzem, kâfi, sarih, muğlak, bilakis, esasen, tetkik, mukayese, şiraze, kıstas*) tercih edilir.
3. **Teknik Terim Dokunulmazlığı:**
   Yazılım ve mühendislik kavramları (`commit`, `deadlock`, `race condition`, `API`, `hook`, `SQLite WAL`, `OAuth`) asla zorlama biçimde Türkçeleştirilmez; teknik terim olduğu gibi korunur, onu çevreleyen Türkçe cümle ise yüksek bir belâgatle inşa edilir.

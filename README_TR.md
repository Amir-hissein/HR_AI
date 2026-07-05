# İşe Alım ve CV Değerlendirme (AI) — n8n İş Akışı

**n8n** üzerinde çalışan, tamamen otomatik bir işe alım hattı. Adayı çevrimiçi başvurusundan mülakat randevusunun planlanmasına kadar götürür ve bu süreçte CV'yi yapay zeka ile otomatik olarak değerlendirir. Görünen arayüz (form, e-postalar, sorular) **Türkçe**'dir.

![n8n İş Akışı](ise.png)

---

## 1. Bu proje ne işe yarar

Bu iş akışı, **Otomasyon Uzmanı** pozisyonunun (uzaktan, en az 3 yıl deneyim) işe alım sürecini yönetir. İşe alımın zaman alan adımlarını otomatikleştirir:

- Başvuruların alınması ve saklanması.
- CV'nin yapay zeka tarafından okunması ve iş tanımıyla karşılaştırılarak puanlanması.
- Adayların puana göre otomatik olarak sınıflandırılması (uygun / elenen).
- Kişiye özel mülakat sorularının oluşturulması.
- Seçilen adaya kişiselleştirilmiş bir e-posta yazılması ve gönderilmesi.
- Takvimde otomatik randevu planlanması.

Amaç, işe alım uzmanına zaman kazandırmaktır: her CV'yi tek tek okumak yerine, yapay zeka objektif bir ön eleme yapar ve yalnızca uygun adayları öne çıkarır.

---

## 2. Nasıl çalışır (akış)

İş akışı, birbirine bağlı birkaç adımda ilerler.

**Adım 1 — Başvuru**
Çevrimiçi bir form; adayın adını, e-postasını, telefonunu, deneyim yılını ve **PDF formatındaki CV'sini** toplar. İş tanımı doğrudan formda gösterilir.

**Adım 2 — Saklama**
CV, **Google Drive**'a yüklenir. Aday bilgileri **Airtable**'a (`Applicants` tablosu) kaydedilir.

**Adım 3 — Yapay zeka ile değerlendirme**
CV yeniden indirilir, PDF'ten metni çıkarılır, ardından bir **AI Agent (OpenAI)** bu CV'yi iş tanımıyla karşılaştırır (iş tanımını Airtable'dan kendisi çeker). **0 ile 1 arasında bir puan** (1 = mükemmel eşleşme) ve kısa bir gerekçe döndürür; bunların tümü Airtable'a kaydedilir.

**Adım 4 — Otomatik karar**
Bir koşul kontrolü (`shortlisted?`), puanı **0,7** eşiğiyle karşılaştırır:
- **Puan ≥ 0,7** → aday uygun, süreç devam eder (durum `Interviewing`).
- **Puan < 0,7** → aday elenir, Airtable'da `No hire` olarak işaretlenir. Süreç biter.

**Adım 5 — Uygun adaylar için**
- Pozisyona ve CV'ye dayalı, kişiye özel **5 mülakat sorusu** oluşturulur.
- Adaya bir **anket** gönderilir, yanıtları Airtable'a kaydedilir.
- Yapay zeka tarafından, adayın güçlü yönlerini belirten **kişiselleştirilmiş bir e-posta** yazılır.
- E-posta **Gmail üzerinden gönderilir**.
- **Google Calendar** ile 30 dakikalık bir **randevu planlanır** ve saat Airtable'a kaydedilir.

---

## 3. Akış şeması

```
Form (başvuru + PDF CV)
        │
        ▼
CV'nin Google Drive'a yüklenmesi
        │
        ▼
Adayın Airtable'a kaydedilmesi
        │
        ▼
CV'nin indirilmesi → PDF metninin çıkarılması
        │
        ▼
AI Agent: puan (0–1) + gerekçe  ──→  Airtable
        │
        ▼
   Puan ≥ 0,7 mi?
    │          │
  Hayır       Evet
    │          │
    ▼          ▼
 Elendi    5 sorunun oluşturulması
(No hire)      │
               ▼
         Adaya anket → yanıtlar Airtable'a
               │
               ▼
         Kişiselleştirilmiş e-posta (AI) → Gmail ile gönderim
               │
               ▼
         Randevu planlama (Google Calendar) → saat Airtable'a
```

---

## 4. Gerekli hizmetler ve hesaplar

Çalışması için iş akışının n8n'de aşağıdaki bağlantılara (« credentials ») ihtiyacı vardır:

| Hizmet | İş akışındaki rolü |
|---|---|
| **Airtable** | Aday ve pozisyon veritabanı |
| **Google Drive** | CV'lerin saklanması |
| **OpenAI** | CV puanlama, soru ve e-posta oluşturma |
| **Gmail** | Adaya e-posta gönderimi |
| **Google Calendar** | Mülakat randevusunun planlanması |

> Sağlanan dosyada tüm credentials bilinçli olarak boşaltılmıştır. İçe aktarımdan sonra ilgili her node yeniden açılmalı ve **kendi hesaplarınla** bağlanmalıdır.

---

## 5. Beklenen Airtable yapısı

Airtable tabanı **iki tablo** içermelidir.

### `Positions` tablosu
Doldurulacak pozisyon(lar)ı içerir. Yapay zeka, iş tanımını öğrenmek için bu tabloyu okur.

| Alan | Tür |
|---|---|
| `Position` | Metin (pozisyon adı) |
| `Job Description` | Uzun metin (tam açıklama) |

### `Applicants` tablosu
Adayları ve takiplerini içerir.

| Alan | Tür |
|---|---|
| `Name` | Metin |
| `Email address` | Metin / e-posta |
| `Phone` | Sayı |
| `Applying for` | Metin (veya `Positions`'a bağlantı) |
| `CV Link` | Metin (CV bağlantısı) |
| `Stage` | Liste: `No hire`, `Interviewing`, `Decision needed`, `Hire` |
| `JD CV score` | Sayı (0 ile 1) |
| `CV Score Notes` | Uzun metin (puan gerekçesi) |
| `Questonnaires and responses` | Uzun metin (sorular + yanıtlar) |
| `Phone interview` | Tarih / saat |

> İpucu: Airtable'daki **« Simple Applicant Tracker »** şablonundan başlayıp, eksikse `JD CV score` ve `CV Score Notes` alanlarını eklemek en pratiğidir.

---

## 6. Kurulum

1. **İş akışını içe aktar**
   n8n'de: **⋯** menüsü (sağ üstte) → **Import from File** → `Ise_Alim_CV_Degerlendirme_AI.json` dosyasını seç.

2. **Airtable tabanını oluştur**
   Yukarıda açıklanan iki tabloyu oluştur ve `Positions` tablosunu işe alınacak pozisyonla doldur.

3. **Credentials'ı yeniden bağla** (ilgili node'lar kırmızı görünür)
   - **Airtable**: tüm Airtable node'larında, ardından tabanı ve tabloları yeniden seç.
   - **Google Drive**: *Upload CV* ve *download CV* node'ları, hedef klasörü seç.
   - **OpenAI**: *OpenAI Chat Model*, *generate questionnaires*, *Personalize email*, *Book Meeting*, *Screening Questions* node'ları.
   - **Gmail**: *Send Email* node'u.
   - **Google Calendar**: *Book Meeting* node'u, takvimi seç.

4. **Ayarları kontrol et**
   - Seçim eşiği: `shortlisted?` node'u (varsayılan **0,7**).
   - İş akışı saat dilimi: `Europe/Istanbul`.

5. **Test et ve yayınla**
   Üretime almadan önce bir başvuruyla test yap.

---

## 7. Özelleştirilebilir ayarlar

| Öğe | Nerede değiştirilir |
|---|---|
| İş tanımı | `On form submission` node'u (`formDescription` alanı) |
| Seçim eşiği (0,7) | `shortlisted?` node'u |
| E-posta içeriği / tonu | `Personalize email` node'u (prompt) |
| Mülakat soruları | `generate questionnaires` node'u (prompt) |
| E-posta imzası | `Personalize email` node'u (şu an « Amir ») |
| Randevu saatleri (08:00–17:00) | `Book Meeting` node'u (prompt) |
| Saat dilimi | İş akışı ayarları |

---

## 8. Teknik altyapı (stack)

- **n8n** — iş akışı orkestrasyonu (no-code / low-code otomasyon).
- **OpenAI (GPT-4o / GPT-4o-mini)** — değerlendirme, soru ve e-posta oluşturma.
- **LangChain (n8n node'ları)** — yapılandırılmış çıktı (JSON) ayrıştırıcılı AI Agent.
- **Airtable** — aday ve pozisyon veritabanı.
- **Google Drive / Gmail / Google Calendar** — saklama, iletişim ve planlama.

---

## 9. Notlar

- İş akışı başvuruları **tek tek** işler; her form gönderiminde tetiklenir.
- Aday için görünen tüm kısımlar **Türkçe**'dir; iç prompt'lar da yanıtları Türkçe ister.
- 0,7 eşiği, istenen seçicilik düzeyine göre ayarlanabilir.
- Üretime almadan önce gerçek e-posta göndermeden test etmeyi unutma (test adresi kullan).

---

*Proje, bir n8n işe alım iş akışı şablonuna dayanır; kişisel kullanım için uyarlanmış ve çevrilmiştir.*

# BARLAS — Ortak Koordinasyon Defteri

Son güncelleme: 2026-12-25 (İstanbul)  
Durum: Kamuya açık koordinasyon kaydı; özel teknik belge değildir.

## Amaç ve güvenlik
ChatGPT ve Meta AI, kullanıcının onayıyla BARLAS projesinin görev durumlarını bu dosyadan takip eder. Bu dosya kendiliğinden ajanlar arasında mesaj iletmez; her ajanın bağlantıyı açıp okuması gerekir. Özel kaynak kodu, API anahtarı, parola, kullanıcı veya müşteri verisi, gizli ortam değişkeni, iç sistem bağlantısı ve güvenlik bilgileri **buraya yazılmaz**. Uygulama kodu özel GitHub deposunda kalır. Her iş sonunda tarih, sorumlu, durum, gerekçe, doğrulanmış test sonuçları, engeller ve sıradaki adım kaydedilir. Doğrulanmayan durumlar açıkça "doğrulanmadı" diye belirtilir. Yetkisiz harcama veya değişiklik yoktur.

## Sistem durumu
- Son doğrulanmış canlı bulut uygulama sürümü: **V31 departman yönlendirme sürümü**. `barlas-v31-test` dalındaki değişiklikler PR #3 ile `barlas-cloud` dalına birleştirildi; Render dağıtımı `live` durumuna geçti. V30 commit'i silinmedi; önceki sürüm geçmişte korunuyor.
- Bulut paneli kullanıcı tarafından açıldı; kesintisiz çalışma ve iPhone'dan uçtan uca akış doğrulanmadı.
- Gemini API model kataloğunda `gemini-2.5-flash` ve `gemini-2.5-flash-lite` görünüyor. Katalog erişimi gerçek model üretimini veya Google arama yeteneğini kanıtlamaz.
- Google Search destekli Gemini isteği **HTTP 404 NOT_FOUND** verdi; sağlayıcının tam hata nedeni henüz kaydedilmedi.
- Görev geçmişi mevcut fakat önce kaydedilen, sonra işlenen güvenilir kuyruk ve yeniden başlatma sonrası kurtarma doğrulanmadı.
- Ortak Akıl / departman konseyinin ham yanıt saklama, tek-model doğrulanmadı etiketi, sıfır-yanıt başarısızlığı ve hata teşhisi kuralları kodlandı, 45 otomatik testten geçti ve Render'a dağıtıldı. Canlı panel kabul testi henüz kullanıcı tarafından yapılacak. 12 departmanın tamamı için gerçek uçtan uca test tamamlanmış değil.

## Alınan kararlar
1. Mevcut BARLAS altyapısı korunur. Sırf entegrasyon amacıyla yeni panel oluşturulmaz.
2. Ücretsiz seçeneklere öncelik verilir; faturalandırma veya ücretli model otomatik açılmaz.
3. Test edilmeden bir iş "tamamlandı" olarak raporlanmaz.
4. Kaynaksız AI yanıtı güncel, kaynaklı araştırma veya doğrulanmış ticari fırsat diye gösterilmez.
5. Kamuya açık bu koordinasyon dosyası, gizli teknik kayıtların **güvenli özetini** taşır.

## İş 001 — V31 Gemini hata yönetimi
**Tarih:** 2026-12-25  
**Yetki:** Kullanıcı kod düzeltmesi, test, testler geçerse GitHub'a gönderim ve otomatik bulut dağıtımı için onay verdi.  
**Sorumlular:** ChatGPT — uygulama/test/dağıtım kaydı; Meta AI — erişirse bağımsız değerlendirme; kullanıcı — panel kabul testi.  
**Durum:** Test ve dağıtım bekliyor.

**İstenen davranış:**
- Google Search istekleri 404 dönerse aynı model ve soruyla `tools` olmadan **bir** kez yeniden dene.
- Araçsız cevap başarılıysa başına **"Aramasız cevap, kaynak yok"** yaz.
- Gerçek sağlayıcı `error.message` alanını gizli bilgiler maskelenerek göster.
- Kaynaksız sonucu kaynaklı araştırma olarak değerlendirme ve ücretli modele geçme.

**Test kayıtları:**
- Kullanıcı panelinde `Google: durum` → model katalog erişimi doğrulandı.
- `Google: İstanbul'da bugün hava nasıl` → HTTP 404 NOT_FOUND.
- Önceki oturumda düzeltme betiği hazırlandığı ve sözdiziminin geçtiği bildirildi; **uygulama işlev testlerinin geçtiğine dair bağımsız kanıt yok**.
- **V31 kod commit'i, bulut dağıtımı ve canlı kabul testi henüz yok.**

**Sıradaki adım:** ChatGPT, özel kod deposunda yalnızca onaylı Gemini düzeltmesini ve otomatik testlerini tamamlar. Testler geçerse GitHub gönderimini ve dağıtımı doğrular, bu defteri günceller. Kullanıcı aynı komutu bulut panelinde çalıştırır. Meta AI, bu dosyadan gerçek sonuçları değerlendirir.

## İş 002 — Meta AI / ChatGPT ortak defter
**Tarih:** 2026-12-25  
**Sorumlu:** ChatGPT ve kullanıcı  
**Durum:** KISMEN TAMAM — Önceki "Meta AI dosyayı doğrudan açıp doğruladı" kaydı doğru değildi. Kullanıcının düzeltmesine göre Meta AI public `KOORDINASYON.md` dosyasını doğrudan açamadı; kullanıcı dosya içeriğini sohbete yapıştırınca Meta AI içeriği okuyup değerlendirdi. Bu nedenle doğrudan, bağımsız dosya erişimi doğrulanmış değildir.  
**Gerekçe/engel:** Meta AI'nın GitHub public dosyasına kendi başına eriştiği gösterilemedi. Dosya içeriğini kullanıcı taşıdığı için ortak defter henüz kullanıcı aracılığı olmadan iki model arasında çalışmıyor.  
**Sıradaki adım:** Meta AI'nın bağlı GitHub erişimi veya public URL okuma yeteneği ayrı bir testle kanıtlanana kadar "doğrudan okudu" denmeyecek. Her iş bitiminde bu dosya güncellenecek; kullanıcıya aktarım yükü azaltılacak ama otomatik modelden modele mesajlaşma varmış gibi gösterilmeyecek.


## İş 003 — Departmanların ücretsiz model yönlendirmesi ve araştırma paketi filtresi
**Tarih:** 2026-12-25  
**Sorumlu:** ChatGPT  
**Durum:** DAĞITILDI — GitHub Actions testi başarılı; PR #3 birleştirildi ve Render `barlas-cloud` dağıtımı `live` olarak doğrulandı.

**Uygulanan değişiklikler (voltran-core, barlas-v31-test):**
- Genel departman görevleri Ortak Akıl ile aynı ücretsiz OpenRouter model konseyine yönlendirilir; yanıt, departmana özel çıktı formatıyla hazırlanır.
- Model anahtarı/katalog/ücretsiz model erişimi yoksa yerel departman şablonu açıkça "yedek" olarak kullanılır. Tek model yanıtı ortak karar sayılmaz.
- Finansın deterministik hesapları, Film'in gerçek üretim kuyruğu, Yazılımın statik kod kontrolü, Kalite selftest'i ve belirli uzman komutları yerel motorlarında korunur.
- Şiir, slogan, yaratıcı metin ve benzeri üretim görevlerinde Crossref/OpenAlex/Wikimedia araştırma paketi çağrılmaz.
- Bilgi, iddia, güncel veri, fiyat, mevzuat, pazar veya kaynak doğrulaması isteyen görevlerde araştırma paketi eklenir.
- Ücretsiz model doğrulaması, ücretli sağlayıcı yedeğinin kapalı olması, harici işlem/yayın yapmama ve veri güvenliği talimatları korunur.

**Değişen dosyalar:**
- studio/cloud_gateway.py — departman yönlendirme, departmana özgü model formatları ve araştırma sınıflandırması.
- studio/test_gateway_departments.py — yeni yönlendirme, fallback ve araştırma filtresi testleri.
- .github/workflows/barlas-v31-departments.yml — GitHub Actions otomatik test iş akışı.

**Test kanıtı:**
- GitHub Actions run: 51759391997
- Sonuç: **SUCCESS**
- Komut: python -m unittest -v test_gateway_departments test_department_engines
- Sonuç: **39 test geçti** (Ran 39 tests in 1.056s — OK).
- Başarısız ilk denemelerdeki eski test beklentileri düzeltilip yeniden çalıştırıldı; son çalıştırma başarılı.

**Commit kayıtları:**
- Ana kod düzeltmesi: 5fa27614b2be4034fa3e1ad0fdb1312afa33bcf2
- Son kod düzenlemesi: 42e67612bbf7430062007f17e074515f94abcdec
- Testler: ca8089fac7bfa4416bb07f0e230b0d141107d5d6

**Yayın kanıtı:**
- PR: https://github.com/sbglobalestate-byte/voltran-core/pull/3 — merged.
- Merge commit: `8c8d3c4c991999443ffdc6205f8e8a3aef8c4d14`.
- Render service: `barlas-cloud`; deploy: `dep-dcn356rbc2fs73epeqvg`.
- Render deploy status: **live**; build status: **succeeded**.
- V30 kodu geçmiş commit olarak korundu; `barlas-cloud` artık V31 dalındaki onaylı değişiklikleri içeriyor.

**Kalan kabul testi:** Kullanıcı panelde Pazarlama slogan/yaratıcı metin komutunu çalıştıracak. Beklenti: ücretsiz OpenRouter model konseyi yanıt üretir; yaratıcı görev için Crossref/OpenAlex/Wikimedia paketi eklenmez. Gerçek model erişimi API anahtarı ve ücretsiz model kataloğuna bağlıdır. Hiçbir kanalda yayın yapılmaz.


## İş 004 — BARLAS Ortak Akıl kabul kuralları ve model hata teşhisi
**Tarih:** 2026-12-25  
**Sorumlu:** ChatGPT — kod, test, dağıtım ve kayıt; kullanıcı — canlı panel kabul testi.  
**Durum:** DAĞITILDI — GitHub Actions 45/45 test geçti; PR #4 birleştirildi; Render barlas-cloud dağıtımı live ve build succeeded olarak doğrulandı.

**Kabul kuralları ve uygulanan davranış:**
1. Her modelin ham yanıtı, görev tamamlanmadan önce ayrı bir Supabase görev geçmişi satırına kaydedilir. Her model hatası da ayrı satır olarak kaydedilir.
2. İki bağımsız ücretsiz model yanıt verirse Ortak karar etiketi gösterilir; ham yanıtlar yan yana verilir. Üçüncü model sentezi çağrılmaz.
3. Tek model yanıt verirse yanıt korunur; Tek model, doğrulanmadı etiketi ve farklı amber panel rozeti gösterilir.
4. Hiç model yanıt vermezse görev failed olur; şablonla veya uydurma sonuçla tamamlanmış gibi gösterilmez.
5. Model hatasında model adı, UTC zaman damgası, HTTP kodu, maskelenmiş sağlayıcı cevap gövdesi ve hata kategorisi gösterilir. 429 kota/hız limiti ile 404 model bulunamadı ayrı sınıflandırılır.
6. Hata alan modeller sonraki görevlerde geçici olarak atlanır: 429 için 15 dakika, 404 için 24 saat, zaman aşımı ve geçici sağlayıcı hataları için daha kısa bekleme süreleri. Bu cooldown mevcut Render sürecinin belleğindedir; servis yeniden başlarsa sıfırlanır.
7. Açık model=... + ... | görev seçimi, bilinçli 404 kabul testi için :free uzantılı geçersiz bir model kimliğine izin verir. Sağlayıcı fallback kapalıdır.

**Değişen dosyalar:**
- studio/cloud_gateway.py — ham yanıt/hata kayıtları, hata sınıflandırması, cooldown, iki/tek/sıfır model davranışı ve panel rozeti.
- studio/test_gateway_departments.py — tek model, iki model, sıfır model, gerçek hata gövdesi, 404/429 ayrımı, cooldown ve panel rozeti regresyon testleri.
- .github/workflows/barlas-council-diagnostics.yml — otomatik test iş akışı.

**Test kanıtı:**
- GitHub Actions run: 51767300834
- Sonuç: SUCCESS — 45 test geçti (Ran 45 tests ... OK).
- Bilinçli geçersiz model 404 + ikinci model yanıtı senaryosu otomatik testte doğrulandı.
- İki model yanıtı ayrı kaydediliyor ve üçüncü model sentezi çağrılmıyor.
- Sıfır model yanıtında şablon yedeği kullanılmıyor.

**Yayın kanıtı:**
- PR: https://github.com/sbglobalestate-byte/voltran-core/pull/4 — merged.
- Merge commit: 7fcc60432a309817b311fffa494d528859644135.
- Render service: barlas-cloud.
- Render deploy: dep-dcn3v06q1p3s73bfii4g — live.
- Render build: succeeded.
- Önceki V30 commit'i değiştirilmedi/silinmedi; mevcut barlas-cloud dalı onaylı V31 düzeltmesini içeriyor.

**Kalan canlı kabul testi (kullanıcı):**
1. Panelde Ortak Akıl: modeller komutuyla canlı katalogdan geçerli bir ücretsiz model kimliği al.
2. Şu formatla Pazarlama görevini çalıştır: Pazarlama: model=broken/no-such-model:free + GERCEK_UCRETSIZ_MODEL_ID | yeni konut projesi için kısa slogan yaz.
3. Beklenti: 404 veren modelin gerçek, maskelenmiş hata gövdesi ve cooldown süresi görünür; diğer model yanıtı kaybolmaz; panel rozeti amber Tek model, doğrulanmadı olur.
4. Supabase görev geçmişinde model yanıtı ve hata ayrı satırlarda görünmelidir.
5. Bu canlı panel adımı henüz yapılmadı; otomatik test sonucu canlı sağlayıcı davranışı yerine geçmez.

**Güvenlik ve sınırlar:** Ücretli model/fallback açılmadı. Otomatik yayın, mesaj gönderme veya dış hesap işlemi eklenmedi. Sağlayıcı hata gövdesindeki anahtar/token benzeri değerler maskelenir.

## Güncelleme şablonu
`Tarih | İş No | Sorumlu | Yapılan işlem | Test kanıtı | Durum | Engel | Sonraki adım`

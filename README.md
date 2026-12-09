# Üç Zaman

İngilis dilində **Past Simple, Present Simple və Future Simple** zamanlarında cümlə qurmağı öyrədən pulsuz platforma. Azərbaycan dilində danışanlar üçün hazırlanıb.

## Nələr var

- **Dərslər.** Hər zamanın düsturu (+ / − / ?), siqnal sözlər, yazılış qaydaları, tipik səhvlər, qısa cavablar, Azərbaycan dili şəkilçiləri ilə müqayisə, 6 öyrənmə metodu və qeyri-düzgün fellər cədvəli.
- **Cümlə maşını.** Bir cümləni 3 zamanda və 3 formada, yəni 9 variantda göstərir.
- **7 oyun.** Zaman radarı, Boşluğu doldur, Cümlə qur, Səhvi tap, Çevirici, Tərcüməçi və Fel ustası.
- **8 test.** Səviyyə testi, zamanlara görə testlər, qarışıq imtahan, yazılı test və qeyri-düzgün fellər testi. Testin sonunda nəticə və səhvlərin təhlili göstərilir. AI ilə istənilən mövzuda yeni test də yaratmaq olar.
- **Nümunə bankı.** Təxminən 80 000 cümlə, tərcümə və səsləndirmə ilə.
- **AI müəllim.** Yazışma və mikrofonla səsli zəng.

## İşə salmaq

Səhifə tək bir `index.html` faylıdır. AI müəllim kompüterindəki pulsuz yerli model ([Ollama](https://ollama.com)) ilə işləyir: açar, internet və ödəniş lazım deyil.

```bash
ollama serve                      # Ollama işləmirsə
ollama pull llama3.2:3b           # bir dəfəlik, ~2 GB
python3 -m http.server 8790       # layihə qovluğunda
```

Sonra Chrome-da `http://localhost:8790/#tutor` aç. Səhifə Ollama-nı özü tapır.

> Səhifəni `localhost` üzərindən aç, faylı birbaşa (`file://`) açma: brauzer Ollama-ya müraciətə və mikrofona yalnız `localhost`-da icazə verir.

## Səsli zəng

Görüntülü görüş kimi işləyir: mikrofon açıq qalır, sən susandan 10 saniyə sonra cavabın Emmaya gedir, fikirləşməyə vaxtın olur. Tez göndərmək üçün danışıb qurtaranda **Space** bas.

- **Mövzu:** sərbəst söhbət, öz mövzun və ya hazır mövzulardan biri.
- **Düymələr:** mikrofon, kamera, altyazı, ipucu ("nə deyə bilərəm?"), söhbət yazısı, zəngi bitir.
- Emmanın sözünü kəsmək üçün onun kafelinə bas.
- Səsi tanımaq üçün Chrome tövsiyə olunur. Səsləndirmə macOS-un öz səsləri ilə işləyir.

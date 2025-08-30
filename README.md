# Beraber API

ASP.NET Core tabanlı bir **Web API** projesi. Hızlıca klonlayıp çalıştırabileceğiniz, Swagger ile dokümantasyon sunan bir temel iskelet.

> Bu README; projeyi kolay kurup denemeniz, standart klasörleme ve geliştirme adımlarını netleştirmeniz için hazırlanmıştır.

---

## 🚀 Özellikler

* ASP.NET Core Web API (varsayılan Program.cs / minimal hosting)
* Swagger/OpenAPI ile otomatik dokümantasyon (`/swagger`)
* Katmanlı klasörleme önerisi (Controllers, Models, DTOs, Services, Data)
* EF Core (opsiyonel) için migration komutları örnekleri
* Dotnet CLI ile hızlı çalıştırma

---

## 🧰 Gereksinimler

* **.NET SDK 8.0+**
* (Opsiyonel) **SQL Server / PostgreSQL** gibi bir veritabanı
* (Opsiyonel) **Docker**

```bash
# yüklü sürümü kontrol edin
dotnet --version
```

---

## 📦 Kurulum

```bash
# klonla
git clone https://github.com/mhmtfthunal/Beraber_API.git
cd Beraber_API/Beraber_API

# restore + build
dotnet restore
dotnet build

# çalıştır
dotnet run
```

Tarayıcıda: `https://localhost:xxxx/swagger` (Swagger UI)

> Visual Studio kullanıyorsanız `Beraber_API.sln` üzerinden **F5** ile de çalıştırabilirsiniz.

---

## 🗂️ Önerilen Klasör Yapısı

```
Beraber_API/
├─ Controllers/        # HTTP endpoint’ler
├─ Models/             # Entity/POCO’lar
├─ DTOs/               # Request/Response modelleri
├─ Services/           # İş kuralları / domain servisleri
├─ Data/               # DbContext, Migrations, Repositories
├─ Middleware/         # Özel middleware’ler
├─ Common/             # Sabitler, yardımcılar, sonuç modelleri
└─ Program.cs          # Uygulama başlangıç noktası
```

> Projede henüz bu klasörlerin hepsi olmayabilir; geliştirme ilerledikçe ekleyebilirsiniz.

---

## 🧪 Örnek Endpoint Kullanımı

Swagger üzerinden deneyebilirsiniz. CLI örneği:

```bash
curl -k https://localhost:xxxx/weatherforecast
```

> Varsayılan şablondaki `WeatherForecast` controller’ı veya sizin eklediğiniz controller’lar üzerinden deneme yapın.

---

## ⚙️ Yapılandırma (appsettings)

`appsettings.json` ve `appsettings.Development.json` dosyalarına:

* Connection string
* JWT/Authentication ayarları (varsa)
* Üçüncü parti servis anahtarları

eklenebilir. Hassas veriyi `dotnet user-secrets` ile saklamanız önerilir:

```bash
cd Beraber_API
# örnek: ConnectionStrings:Default
 dotnet user-secrets init
 dotnet user-secrets set "ConnectionStrings:Default" "Server=.;Database=BeraberDb;Trusted_Connection=True;TrustServerCertificate=True"
```

---

## 🗄️ EF Core (opsiyonel)

EF Core kullanıyorsanız komutlar:

```bash
# paket: Microsoft.EntityFrameworkCore.Tools
# ilk migration
 dotnet ef migrations add InitialCreate -s Beraber_API -p Beraber_API

# veritabanını oluştur
 dotnet ef database update -s Beraber_API -p Beraber_API
```

> `-s` (startup) ve `-p` (project) parametrelerini çözüm yapınıza göre uyarlayın.

---

## 🧯 Hata Ayıklama İpuçları

* **Swagger açılmıyor**: `Program.cs` içinde `app.UseSwagger()` ve `app.UseSwaggerUI()` satırlarının Development profilinde aktif olduğundan emin olun.
* **CORS hatası**: `builder.Services.AddCors(...)` ve `app.UseCors(...)` ekleyin.
* **404**: Controller adınızı ve `[Route]`/`[HttpGet]` özniteliklerini kontrol edin.

---

## 🧭 Yol Haritası / TODO

* [ ] `README` içine gerçek modül/endpoint listesini ekle
* [ ] DTO/Validation (FluentValidation vb.)
* [ ] Global hata yönetimi (Exception Middleware + problemDetails)
* [ ] Serilog veya ILogger ile dosya bazlı loglama
* [ ] Dockerfile + docker-compose (DB ile birlikte)
* [ ] CI (GitHub Actions) – build & test & publish

---

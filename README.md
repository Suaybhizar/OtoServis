<div align="center">

# 🔧 OtoServis

### Oto servis yönetim sistemi ve kurumsal web sitesi

ASP.NET MVC 5 · N-Tier Architecture · Entity Framework Code First

![ASP.NET MVC](https://img.shields.io/badge/ASP.NET_MVC-5-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET_Framework-4.7.2-5C2D91?style=for-the-badge&logo=dotnet&logoColor=white)
![Entity Framework](https://img.shields.io/badge/Entity_Framework-6-68217A?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

</div>

---

## 📌 Proje Hakkında

**OtoServis**, bir oto servis işletmesinin hem **müşteri, araç ve iş emri süreçlerini yönettiği** bir yönetim panelini hem de dışarıya açık **dinamik ve responsive kurumsal web sitesini** tek çözümde birleştirir. Sitedeki tüm içerik (slider, kampanyalar, blog, hakkımızda, iletişim) admin panelinden yönetilir.

---

## ✨ Özellikler

### 🛠️ Servis Yönetimi
- 👤 **Müşteri yönetimi** — müşteri kayıtları ve araç bilgileri
- 🚗 **Marka & model** tanımları
- 📋 **İş emri** oluşturma ve takip, yapılan işlemlerin kaydı
- 🔩 **Bakım grupları** ve bakım kalemleri
- 🧾 **RDLC rapor** ile iş emri çıktısı / PDF raporlama

### 🌐 Kurumsal Web Sitesi (CMS)
- 🖼️ Slider, kampanyalar, uygulamalar
- 📰 Blog yönetimi (**TinyMCE** zengin metin editörü)
- 🏢 Hakkımızda ve harita destekli iletişim sayfası

### 🔐 Kullanıcı & Yetki
- ASP.NET Identity ile giriş / kayıt
- Kullanıcı ve rol yönetimi (Roles Admin, Users Admin)

---

## 🏗️ Mimari

```mermaid
flowchart LR
    UI["🖥️ OtoServis.WebUI<br/>ASP.NET MVC 5"] --> BL["⚙️ OtoServis.BusinessLayer"]
    BL --> DAL["🗄️ OtoServis.DataAccessLayer<br/>Entity Framework 6"]
    DAL --> DB[("SQL Server")]
    BL --> ENT["💎 OtoServis.Entities<br/>Servis · Web"]
```

```
OtoServis.sln
├── OtoServis.Entities         → Servis (Müşteri, İş Emri, Bakım, Marka/Model) ve Web (Blog, Slider, Kampanya…) entity'leri
├── OtoServis.DataAccessLayer  → EF Code First context ve veri erişimi
├── OtoServis.BusinessLayer    → İş kuralları
└── OtoServis.WebUI            → MVC 5 arayüz, admin paneli, raporlar
```

---

## 🛠️ Teknolojiler

| Alan | Teknolojiler |
|---|---|
| **Backend** | ASP.NET MVC 5, C#, .NET Framework 4.7.2 |
| **Mimari** | N-Tier (katmanlı) mimari |
| **Veri** | Entity Framework 6 (Code First), SQL Server |
| **Kimlik** | ASP.NET Identity 2 (OWIN) |
| **Raporlama** | Microsoft ReportViewer (RDLC) |
| **Frontend** | Bootstrap, jQuery, JavaScript, TinyMCE |

---

## 🚀 Kurulum

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/Suaybhizar/OtoServis.git
   ```
2. `OtoServis.sln` dosyasını **Visual Studio 2019/2022** ile açın (NuGet paketleri otomatik geri yüklenir).
3. `OtoServis.WebUI/Web.config` içindeki bağlantı cümlesini kendi SQL Server'ınıza göre düzenleyin.
4. Package Manager Console'da (varsayılan proje: `OtoServis.DataAccessLayer`):
   ```powershell
   Update-Database
   ```
5. `OtoServis.WebUI` projesini başlangıç projesi yapıp **F5** ile çalıştırın.

---

## 🎓 Sertifika

Bu proje Udemy'deki *ASP.NET MVC 5 ile Oto Servis Yönetim Sistemi* eğitimi kapsamında geliştirilmiştir.

<div align="center">

<img src="https://user-images.githubusercontent.com/76668077/192120654-88d67c42-8f3d-4cfc-afe0-ab63f37ce8b0.jpg" width="600" alt="Udemy sertifikası">

</div>

---

## 🇬🇧 English

**OtoServis** is an auto repair shop management system combined with a dynamic, responsive company website, built with **ASP.NET MVC 5** on a **N-Tier architecture** with **Entity Framework 6 Code First** and SQL Server. It covers customer, brand/model, work-order and maintenance management, RDLC reporting, ASP.NET Identity user/role management, and a CMS for sliders, campaigns and blog posts (TinyMCE).

---

<div align="center">

Geliştiren: **[Şuayb Hızar](https://github.com/Suaybhizar)** · [LinkedIn](https://www.linkedin.com/in/suayb-hizar-430630146/)

</div>

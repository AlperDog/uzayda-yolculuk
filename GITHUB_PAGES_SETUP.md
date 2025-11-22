# 🚀 GitHub Pages Yayınlama Rehberi

Bu dosya, projenizi GitHub Pages'de yayınlamak için adım adım talimatları içerir.

## 📋 Ön Gereksinimler

- ✅ Git yüklü (zaten yüklü)
- ✅ GitHub hesabı
- ✅ GitHub Desktop veya komut satırı Git bilgisi

## 🔧 Adım 1: GitHub'da Depo Oluşturma

1. GitHub'a giriş yapın: https://github.com/login
2. Sağ üst köşede **"+"** butonuna tıklayın ve **"New repository"** seçin
3. Repository bilgilerini doldurun:
   - **Repository name**: `uzayda-yolculuk` (veya istediğiniz isim)
   - **Description**: "Uzayda Yolculuk: Mesafe Tahmin Oyunu"
   - **Visibility**: Public veya Private (Public önerilir - GitHub Pages ücretsiz)
   - **⚠️ ÖNEMLİ**: "Add a README file" seçeneğini **İŞARETLEMEYİN** (zaten var)
   - **⚠️ ÖNEMLİ**: "Add .gitignore" seçeneğini **İŞARETLEMEYİN** (zaten var)
4. **"Create repository"** butonuna tıklayın

## 📤 Adım 2: Projeyi GitHub'a Push Etme

### Yöntem A: Komut Satırı ile (Önerilen)

1. Terminal/PowerShell'de proje klasörünüzde olduğunuzdan emin olun
2. GitHub'da oluşturduğunuz deponun URL'sini kopyalayın (örnek: `https://github.com/kullanici-adi/uzayda-yolculuk.git`)
3. Aşağıdaki komutları sırayla çalıştırın:

```bash
# GitHub remote ekleme (URL'yi kendi deponuzla değiştirin)
git remote add origin https://github.com/KULLANICI-ADI/DEPO-ADI.git

# Dosyaları GitHub'a push etme
git push -u origin main
```

**Not**: Eğer SSH kullanıyorsanız URL şu şekilde olmalı:
```bash
git remote add origin git@github.com:KULLANICI-ADI/DEPO-ADI.git
```

### Yöntem B: GitHub Desktop ile

1. GitHub Desktop'u açın
2. **File** > **Add Local Repository** seçin
3. Proje klasörünüzü seçin (`C:\Users\Huawei\Desktop\sinif_7_bilim`)
4. **Publish repository** butonuna tıklayın
5. Repository adını ve açıklamasını girin
6. **"Publish repository"** butonuna tıklayın

## 🌐 Adım 3: GitHub Pages'i Etkinleştirme

1. GitHub'da deponuzun ana sayfasına gidin
2. Üst menüden **"Settings"** sekmesine tıklayın
3. Sol menüden **"Pages"** seçeneğine tıklayın
4. **"Source"** bölümünde:
   - **Branch**: `main` (veya `master`)
   - **Folder**: `/ (root)` seçin
5. **"Save"** butonuna tıklayın
6. Birkaç dakika bekleyin (genellikle 1-2 dakika)

## ✅ Adım 4: Sitenizi Kontrol Etme

1. GitHub Pages sayfasında sitenizin URL'sini göreceksiniz:
   - Format: `https://KULLANICI-ADI.github.io/DEPO-ADI/`
   - Örnek: `https://johndoe.github.io/uzayda-yolculuk/`
2. URL'yi kopyalayıp tarayıcınızda açın
3. Siteniz yayında! 🎉

## 🔄 Güncelleme Yaparken

Projenizde değişiklik yaptıktan sonra:

```bash
# Değişiklikleri kontrol et
git status

# Tüm değişiklikleri ekle
git add .

# Commit oluştur
git commit -m "Açıklama buraya"

# GitHub'a push et
git push
```

GitHub Pages otomatik olarak güncellenecektir (1-2 dakika sürebilir).

## 🐛 Sorun Giderme

### Site Yüklenmiyor
- GitHub Pages ayarlarını kontrol edin
- Repository'nin Public olduğundan emin olun
- Birkaç dakika daha bekleyin (bazen 5-10 dakika sürebilir)

### 404 Hatası
- `index.html` dosyasının repository'nin kök dizininde olduğundan emin olun
- Dosya adının `index.html` olduğundan emin olun (büyük/küçük harf duyarlı)

### Görseller Görünmüyor
- `images/` klasörünün repository'de olduğundan emin olun
- Görsellerin doğru yolda olduğunu kontrol edin (`images/dosya.jpg`)

## 📚 Daha Fazla Bilgi

- [GitHub Pages Dokümantasyonu](https://docs.github.com/en/pages)
- [Git Komutları Rehberi](https://git-scm.com/docs)

---

**İyi şanslar! 🚀**


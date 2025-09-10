# 🌟 İleri Seviye Git & GitHub Rehberi (Git Bash Kullanarak)

**Açıklama:** Bu rehber, Git Bash kullanarak Git ve GitHub işlemlerini kapsamlı şekilde anlatır. Dosya ekleme, commit, push, geri alma, silme ve daha fazlasını kapsar. Detaylı ipuçları, sık yapılan hatalar ve emoji destekli görseller içerir! 🎉

---

## 📌 İçindekiler

1. Git ve GitHub Kurulumu
2. Temel Git Komutları
3. Dosya İşlemleri (Ekle, Commit, Sil, Geri Al)
4. Branch ve Merge İşlemleri
5. Hataları Geri Alma
6. Remote Repos (Uzak Depolar) ile Çalışmak
7. İpuçları & En İyi Uygulamalar

---

## 1️⃣ Git ve GitHub Kurulumu

### Git Kurulumu

* [git-scm.com](https://git-scm.com/) üzerinden Git'i indirin ve kurun 💻
* Kurulumu doğrulamak için:

```
git --version
```

### Git Yapılandırması

* Ad ve e-posta adresinizi ayarlayın:

```
git config --global user.name "Adınız"
git config --global user.email "email@ornek.com"
```

* Yapılandırmayı kontrol edin:

```
git config --list
```

### GitHub Deposu Oluşturma

* GitHub’a gidin ve **New Repository** butonuna tıklayın 🆕
* Depo adını girin, açıklama ekleyin, görünürlüğü Public 🔓/Private 🔒 seçin ve isteğe bağlı olarak README.md ekleyin.
* **Create Repository** butonuna tıklayın ✅

---

## 2️⃣ Temel Git Komutları

### Git'i Projede Başlatma

```
git init
```

* `.git` klasörü oluşturulur ve versiyon takibi başlar.

### Dosya Ekleme

* Tüm dosyaları ekleme:

```
git add .
```

* Belirli dosyaları ekleme:

```
git add index.html style.css
```

### Commit Yapma

```
git commit -m "Commit mesajınız"
```

* Örnek: "Initial commit", "Login özelliği eklendi".

### Durumu Kontrol Etme

```
git status
```

* Staged, unstaged ve untracked dosyaları gösterir.

### Commit Geçmişini Görüntüleme

```
git log
```

* Commit geçmişini listeler.

---

## 3️⃣ Dosya İşlemleri (Ekle, Commit, Sil, Geri Al)

### Dosya Silme

```
git rm dosyaadi
git commit -m "Dosya silindi"
```

### Silinen Dosyayı Geri Getirme

```
git restore dosyaadi
```

### Dosyada Yapılan Değişiklikleri Geri Alma

```
git restore dosyaadi
```

### Dosyayı Stage’den Çıkarma

```
git reset dosyaadi
```

### Tüm Yerel Değişiklikleri İptal Etme

```
git reset --hard
```

* ⚠️ Uyarı: Bu tüm commitlenmemiş değişiklikleri kaybeder.

---

## 4️⃣ Branch ve Merge İşlemleri 🌿

### Yeni Branch Oluşturma

```
git branch ozellik-branch
```

### Branch Değiştirme

```
git checkout ozellik-branch
```

### Branch Birleştirme

```
git checkout main
git merge ozellik-branch
```

### Branch Silme

```
git branch -d ozellik-branch
```

* Birleştirilmemiş branch'i silmek için `-D` kullanın.

---

## 5️⃣ Hataları Geri Alma 🔄

### Commit Geri Alma

```
git revert commit_id
```

* Yapılan değişiklikleri geri alan yeni commit oluşturur.

### Belirli Commit'e Reset Atma

```
git reset --hard commit_id
```

* HEAD’i belirtilen commit’e taşır. ⚠️ Bu commit sonrası değişiklikler kaybolur.

### Silinen Dosyayı Geri Getirme

```
git checkout HEAD dosyaadi
```

* Son commit’ten silinen dosyayı geri getirir.

---

## 6️⃣ Remote Repos (Uzak Depolar) ile Çalışmak 🌐

### Remote Ekleme

```
git remote add origin https://github.com/kullaniciadi/repo.git
```

### Remote Depoları Görüntüleme

```
git remote -v
```

### Push Yapma

```
git push origin main
```

* Default branch master ise `main` yerine `master` kullanın.
* Authentication hatası → PAT kullanın.

### Pull Yapma

```
git pull origin main
```

* Remote değişiklikleri alır ve birleştirir.

### Repository Klonlama

```
git clone https://github.com/kullaniciadi/repo.git
```

* Remote depoyu yerel bilgisayara kopyalar.

---

## 7️⃣ İpuçları & En İyi Uygulamalar 💡

* `.gitignore` ile gereksiz dosyaları yüklemeyi engelleyin (node\_modules, .env).
* Commitleri sık yapın, geçmişi temiz tutar.
* Push etmeden önce pull yapın, çatışmaları önler.
* Branch kullanarak özellikler ve bug düzeltmeleri yönetin.
* Status ve logları sık kontrol edin.
* `reset --hard` kullanmadan önce önemli dosyaları yedekleyin ⚠️.
* Commit mesajlarında emoji kullanmak takip etmeyi kolaylaştırır 🎨

---

🎉 Tebrikler! Artık Git ve GitHub işlemlerini Git Bash ile güvenle yönetebilirsiniz.

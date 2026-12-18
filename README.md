# 🕵️ Köstəbək & 🎭 Mafiya — Ailə Parti Oyunu

Ailə ortamında oynamaq üçün söz və rol oyunu. 3–20 oyunçu.

## İki üsul
- **📱 Bir telefonda** — telefon əldən-ələ ötürülür, hər kəs öz sözünə baxıb çarxı fırladır (köhnə rejim, olduğu kimi qalıb).
- **🌐 Onlayn otaq** — aparıcı otaq yaradır, digərləri 5 hərfli kodla **öz telefonlarından** qoşulur. Söz/rol, taymer, səsvermə və xallar hər kəsin telefonunda görünür. Ayrı server lazım deyil (PeerJS / WebRTC).

## APK necə alınır
Hər dəfə `main` budağına dəyişiklik göndəriləndə GitHub Actions avtomatik:
1. Android APK yığır → **Releases** bölməsində `Kostebek-Mafiya-v1.4.X.apk`
2. Brauzer versiyasını **GitHub Pages**-ə qoyur (iPhone-lular da qoşula bilsin)

Brauzer versiyası üçün bir dəfəlik: **Settings → Pages → Source: GitHub Actions**.

## Fayllar
- `www/index.html` — bütün oyun
- `www/peerjs.min.js` — onlayn bağlantı kitabxanası
- `.github/workflows/build-apk.yml` — APK yığan avtomatik iş
- `keystore/debug.keystore` — sabit imza (yeni versiya köhnənin üstünə qurulsun deyə)

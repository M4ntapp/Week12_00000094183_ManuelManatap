# Week 12 – Manuel Manatap (00000094183)
## Push Notifications with Expo & Firebase

Modifikasi dari Week 11 — menambahkan notifikasi saat data berhasil/gagal disimpan ke Supabase, lengkap dengan Latitude dan Longitude.

---

## Cara Menjalankan

### 1. Install dependencies
```bash
npm install --legacy-peer-deps
or 
npm install
```

### 2. Buat file `.env` di root project
```
EXPO_PUBLIC_SUPABASE_URL=https://vjhhgogltwpofreuxcdk.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=sb_publishable_RlJaRV01ZHD9MxVvr1d9jw_J3TzPlGL
```

### 3. Jalankan aplikasi
```bash
npx expo start
```
- Tekan **s** untuk switch ke Expo Go mode
- Scan QR code dengan aplikasi **Expo Go** di HP

### 4. Build APK (Android)
Install EAS CLI:
```bash
npm install -g eas-cli
```
Login ke akun Expo:
```bash
eas login
```
Build APK:
```bash
eas build --profile development --platform android
```
- Tunggu build selesai
- Download APK dari link yang muncul di terminal atau di expo.dev
- Install APK di HP Android
- Jalankan dev server:
```bash
npx expo start --dev-client
```
- Scan QR code dengan APK yang sudah diinstall

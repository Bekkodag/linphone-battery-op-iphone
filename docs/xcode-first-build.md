# Xcode’da birinchi build

Bu yo‘riqnoma `com.bekkodag.linphonebattery` forkini avval simulator’da
tekshirish uchun. Simulator build’i iPhone qulflanganda kiruvchi qo‘ng‘iroq
kelishini sinamaydi. App Store’dagi Linphone’ni hozircha o‘chirmang.

1. Mac’da Terminal oching va kodni yangilang:

   ```sh
   cd /Users/bekzod/codex-projects-Mac-Mini/linphone-iphone
   git pull github main
   open LinphoneApp.xcodeproj
   ```

2. Xcode oynasining yuqorisida **Linphone** scheme’ini tanlang. Uning yonidan
   mavjud **iPhone Simulator**ni tanlang. Paketlar yuklanib tugashini kuting.

3. **Product → Clean Build Folder** (`Shift + Command + K`), keyin
   **Product → Build** (`Command + B`) ni bosing. Build muvaffaqiyatli bo‘lsa,
   **Product → Run** (`Command + R`) ni bosing.

4. Agar hali ham `Z2V957B3D6` yoki `org.linphone.phone` xatosi ko‘rinsa,
   Mac’dagi kod yangilanmagan bo‘lishi mumkin. Terminal’da `git log -1 --oneline`
   orqali so‘nggi commitni tekshiring va Xcode loyihasini qayta oching.

5. Haqiqiy iPhone’ga o‘rnatish uchun Xcode → Settings → Accounts’da Apple
   ID’ingizni qo‘shing. Loyiha → Targets ichidagi **LinphoneApp**,
   **msgNotificationService**, **linphoneExtension** va **intentsExtension**
   uchun **Signing & Capabilities** sahifasida **Automatically manage signing**ni
   yoqing va o‘z Team’ingizni tanlang. Fork Bundle ID’lari allaqachon
   `com.bekkodag.linphonebattery` asosida sozlangan. Shundan keyin iPhone’ni
   destination sifatida tanlab Build/Run qiling.

6. Bepul Personal Team App Groups yoki Push Notifications huquqini bermasa,
   Xcode provisioning xatosi ko‘rsatadi. Bunday holda simulator’da kodni
   build qilish mumkin, ammo qulflangan ekranda VoIP push’ni sinab bo‘lmaydi.
   App’ni o‘rnatishning o‘zi FreePBX’dan push kelishini ta’minlamaydi:
   [server va VPN tartibi](freepbx-wireguard-ios.md) ham talab etiladi.

`Run Script` haqida eski ogohlantirish chiqsa, yangi commitga o‘tilganini
tekshiring. Forkda Linphone’ning Crashlytics upload skripti olib tashlangan;
Git versiyasini yozadigan skript esa har bir build’da ataylab ishlaydi.

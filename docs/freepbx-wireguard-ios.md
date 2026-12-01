# FreePBX + WireGuard: qulflangan iPhone’da kiruvchi qo‘ng‘iroqlar

## Kod tekshiruvi

Bu repoda iOS qo‘ng‘iroqni ko‘rsatish uchun kerakli asosiy qismlar bor:

- `Linphone/Core/CoreContext.swift` Linphone core’da `callkitEnabled` va
  `pushNotificationEnabled` qiymatlarini yoqadi. SDK’ning tarmoq holatini
  kuzatish sozlamasi `Linphone/Ressources/linphonerc-factory` ichida yoqilgan.
- `Linphone/LinphoneApp.swift` PushKit va bildirishnoma integratsiyasini
  boshlaydi. VoIP push va SIP qo‘ng‘iroqni SDK qayta ishlaydi.
- `Linphone/TelecomManager/TelecomManager.swift` `PushIncomingReceived` holatini
  CallKit kiruvchi qo‘ng‘irog‘iga aylantiradi.
- `Linphone/Info.plist` ichida `voip` background mode bor;
  `Linphone/Linphone.entitlements` ichida APNs entitlement bor.
- Yangi SIP hisob uchun `AccountLoginViewModel.swift` pushni boshidan yoqadi.
  Mavjud hisobda esa `AccountSettingsViewModel.swift`dagi push tugmasi orqali
  `pushNotificationAllowed` va `remotePushNotificationAllowed`ni yoqish kerak.

Shu sababli ilovaning SIP keepalive vaqtini qisqartirish yoki doim fonda
ishlashga urinish muammoni hal qilmaydi. iOS ilovani to‘xtatgandan so‘ng
kiruvchi SIP INVITE ilovani o‘zi uyg‘ota olmaydi.

## Kerakli aloqa ketma-ketligi

1. iPhone WireGuard orqali ichki FreePBX’ga ulanadi. SIP hisob pushga ruxsat
   bilan ro‘yxatdan o‘tadi; REGISTER Contact’da `pn-provider`, `pn-param` va
   `pn-prid` bo‘lishi tekshiriladi.
2. Telefon uxlaganda FreePBX yoki uning oldidagi SIP push gateway kiruvchi
   qo‘ng‘iroqni ushlab turadi va shu qurilma uchun VoIP push so‘raydi.
3. APNs iPhone’ni uyg‘otadi; ilova darhol CallKit’ga kiruvchi qo‘ng‘iroqni
   bildiradi. Shu paytda WireGuard tunnel orqali SIP qayta ulanadi.
4. SIP REGISTER yangilangach, ushlab turilgan INVITE ilovaga yetkaziladi.
   Push va INVITE uchun Call-ID bir xil bo‘lishi kerak.

PBX’ni internetga ochish shart emas. Ammo push yuboradigan xizmat APNs’ga
chiqa olishi, iPhone esa uyg‘onganda WireGuard orqali PBX’ga yetib borishi
kerak. WireGuard’ning on-demand rejimi va APNs’ga internet ulanishi alohida
tekshiriladi.

## Server tomoni

FreePBX’ning oddiy SIP extension’i VoIP push xizmatining o‘rnini bosmaydi.
Linphone [Flexisip Push Gateway](https://www.linphone.org/en/flexisip-sip-server/)
rejimini mavjud SIP serveri, jumladan Asterisk, bilan ishlatishni tavsiya
qiladi. Gateway’ni sozlashda FreePBX ro‘yxatdan o‘tgan Contact URI’dagi push
parametrlarini saqlashi va qo‘ng‘iroqlar gateway orqali to‘g‘ri yo‘naltirilishi
shart. Alternativ yo‘l — FreePBX qo‘ng‘iroq voqeasidan Linphone’ning
autentifikatsiyalangan [push API’siga](https://wiki.linphone.org/xwiki/wiki/public/view/Linphone/Sending%20push%20notification%20to%20Linphone%20mobile%20Apps/)
so‘rov yuborish. Ikkala yo‘l ham PBX konfiguratsiyasini talab qiladi.
App Store’dagi Linphone uchun APNs kaliti Linphone’ga tegishli; o‘zingiz
o‘rnatgan Flexisip serveriga o‘sha kalit avtomatik berilmaydi. Shu ilovaga
push yuborish uchun Linphone’ning ruxsatli push xizmati/API’si kerak.
O‘zingiz build qilgan fork uchun esa alohida Apple APNs kaliti va aynan shu
forkning Bundle ID’si bilan ishlaydigan push xizmati kerak.

## Xcode va APNs

Fork uchun Bundle ID `com.bekkodag.linphonebattery`ga o‘zgartirilgan va
Linphone’ning Team ID’si olib tashlangan. Apple signing Team’ini Xcode’da
o‘zingiz tanlaysiz. Linphone’ning Firebase Crashlytics integratsiyasi bu
forkda o‘chirilgan. PushKit bilan ishlaydigan iPhone build’i uchun mos
signing, App Groups va APNs yuborish huquqi kerak; serverdagi APNs kaliti
ham aynan shu ilovaga mos bo‘lishi kerak. Debug build
`apns.dev`, Release build `apns` providerini ishlatadi. Xcode’da sinov uchun
haqiqiy iPhone kerak; simulator ekran qulflanganda haqiqiy APNs/PBX jarayonini
isbotlamaydi. APNs kalitlari va SIP/VPN parollarini repoga qo‘shmang.

Apple’ning oddiy Personal Team hisobida Xcode’dan o‘z telefoniga ilova
o‘rnatib ko‘rish mumkin, ammo ilg‘or signing imkoniyatlari cheklangan.
Xcode Push Notifications yoki App Groups uchun provisioning bermasa, ilovani
build qilish bilan qulflangan ekran qo‘ng‘irog‘ini sinab bo‘lmaydi. Bu holda
avval App Store Linphone bilan server integratsiyasini sinash ma’qul.

## Sinov tartibi

1. App Store Linphone va WireGuard bilan ekrani ochiq holatda ikki yo‘nalishda
   SIP qo‘ng‘iroqlarini tekshiring. Hisobda push ruxsatini yoqing.
2. Telefonni kamida besh daqiqa qulflang. WireGuard tunnel holatini tekshiring;
   sinovni Wi-Fi va mobil tarmoqda alohida takrorlang.
3. Boshqa extension’dan qo‘ng‘iroq qiling. PBX/gateway logida qo‘ng‘iroq,
   APNs’ga push so‘rovi va uning javobi borligini aniqlang.
4. iPhone logida VoIP push kelganini, CallKit ko‘ringanini, SIP REGISTER
   yangilanganini va INVITE yetganini ketma-ket tekshiring. Qo‘ng‘iroq
   qabul qilingach, ikki tomonda audio borligini tekshiring.
5. Push yuborilmasa — PBX/gateway konfiguratsiyasini; push kelib, REGISTER
   bo‘lmasa — WireGuard va SIP marshrutini; REGISTER bo‘lib, INVITE kelmasa —
   PBX/gateway routing va Call-ID’ni tekshiring.

Rasmiy manbalar: [Apple PushKit](https://developer.apple.com/documentation/pushkit/responding-to-voip-notifications-from-pushkit),
[Linphone iOS push tavsifi](https://wiki.linphone.org/xwiki/wiki/public/view/Lib/Features/Push%20notifications/IOS%20push%20notification%20management/),
[Linphone uchinchi tomon SIP serveri bilan push](https://wiki.linphone.org/xwiki/wiki/public/view/Linphone/Sending%20push%20notification%20to%20Linphone%20mobile%20Apps/).

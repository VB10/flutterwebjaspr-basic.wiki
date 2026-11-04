# Flutter Web ve Jaspr: aynı uygulama, iki kez

Uydurma bir moda mağazası olan **ModaPazar**'ın Giriş ve Ana Sayfa ekranlarını aynı API'ye karşı iki kez yazdık: bir kez **Flutter Web** ile, bir kez **Jaspr** ile. Amaç şu soruyu kodla cevaplamak: *Dart biliyorsan web'e hangi yoldan çıkmalısın?*

**Görsel anlatım (video için hazırlanan sayfa):** https://claude.ai/artifact/2TQ84NSA2SkAVRmX5FC5vb

Aşağıdaki özet aynı sayfanın metin hâli.

---

## Proje haritası

```
api/          shelf, sahte backend: POST /auth/login, GET /home, GET /me   (:8080)
flutter_web/  Flutter Web: Cubit, freezed, go_router, gen-l10n
jaspr_web/    Jaspr (static, çok sayfa): aynı Cubit'ler, HTML + CSS      (:8081)
```

Demo girişi: `demo@vb10.dev` ya da `0555 123 45 67`, şifre `123456`. `down@…` ile başlayan e-posta 500 döner, başka her şey 401.

## Teknik olarak ne yapıyorlar

| | Flutter Web | Jaspr |
|---|---|---|
| Derleme | `flutter build web`: Dart → `main.dart.js` (`--wasm` ile WebAssembly) | `jaspr build`: `main.server.dart` Dart VM'de çalışır, her route bir HTML dosyasına yazılır |
| Tarayıcıya gelen | Her adres için aynı `index.html` + Flutter'ın çizim motoru (CanvasKit) | Hazır HTML + CSS, ardından `main.client.dart.js` (`defer`) |
| Ekran nasıl oluşuyor | Widget → Element → RenderObject → layout → paint, sonuç canvas'a piksel | HTML zaten hazır; `@client` bileşenler (`<!--@login_view-->`) tarayıcıda canlandırılır (hydration) |
| Yazı alanı, erişilebilirlik | Görünmez bir `<input>` ve ayrı bir semantics ağacı (`flt-semantics`) | Gerçek `<form>`, `<label>`, `<input>`, `<h1>` |
| Gezinme | go_router, tek sayfa uygulama, sayfa yeniden yüklenmez | `jaspr_router`, her route ayrı dosya, geçiş tam sayfa yüklemesi |

**Aynı tıklama, iki yol ("Giriş Yap"):**

- Flutter: pointer event → Flutter hit-test → `onPressed` → `LoginCubit.submit` → `BlocBuilder` rebuild → canvas yeniden boyanır
- Jaspr: DOM click → `onClick` → `LoginCubit.submit` → `CubitBuilder` setState → sadece değişen DOM düğümleri güncellenir

Ortadaki `LoginCubit.submit` iki tarafta da aynı kod. `package:bloc` saf Dart olduğu için Cubit'ler iki projeye kopyalandı; `diff` sadece üç küçük fark gösteriyor.

## Örnek: giriş ekranı

| Konu | Flutter Web | Jaspr |
|---|---|---|
| İskelet | `BlocProvider` + `BlocListener` + `Scaffold` | `@client` `StatefulComponent` + kendi 47 satırlık `CubitBuilder`'ımız |
| Yerel durum | `TextEditingController`, `ValueNotifier` | Düz alanlar + `setState` |
| E-posta / telefon alanı | `TextField(keyboardType: emailAddress)` | `<form novalidate>`, `<input type="text">`, submit'te `preventDefault()` |
| Başarılı giriş | `const HomeRoute().go(context)` | `window.location.assign('/')` |
| Görünüm | Widget parametreleri (`BoxDecoration`) | Sınıf adı + `css('.mp-login__logo').styles(...)` |
| Metinler | `app_tr.arb` + gen-l10n | `Strings` sınıfı |

Kod: [`flutter_web/lib/features/auth/login/`](https://github.com/VB10/flutterwebjaspr-basic/tree/main/flutter_web/lib/features/auth/login) ve [`jaspr_web/lib/features/login/`](https://github.com/VB10/flutterwebjaspr-basic/tree/main/jaspr_web/lib/features/login)

## Responsive

İki uygulamada da aynı kırılımlar: **600 px** ve **1024 px**.

- **Giriş:** telefonda tam ekran, tablette 480 px'lik form ortada, masaüstünde solda marka paneli ve sağda form.
- **Ana Sayfa:** telefonda ürünler yatay şerit ve alt menü. 600 px'ten itibaren içerik 1200 px'te ortalanır, ürünler ızgara olur. 1024 px'ten itibaren alt menü üstte yatay menüye döner.

Flutter'da karar `ResponsiveBreakpoints.of(context)` ile widget içinde veriliyor. Jaspr'da sadece CSS media query.

## Yolda takıldığımız yerler

- **Jaspr:** `type="email"` verince tarayıcı telefon numarasını bizim kodumuzdan önce reddetti. Çözüm: `type="text"` + `novalidate`, doğrulama Cubit'te.
- **Flutter:** `dart:io` web için derleniyor ama tarayıcıda `UnsupportedError` fırlatıyor. Çözüm: conditional import.
- **Flutter:** `Category` model adı Flutter'ın `@Category` annotation'ıyla çakıştı. Çözüm: `ShopCategory`.
- **Jaspr:** freezed analyzer 13 istiyor, `jaspr_builder` 0.23 ise 12'ye sabitli. Çözüm: modeller elle yazıldı.
- **Jaspr:** `jaspr serve` hot reload'u top-level `final` stil listelerini yeniden çalıştırmıyor. Çözüm: `*_styles.dart` değişince serve'ü yeniden başlat.

## Çalıştır

```sh
cd api && dart run bin/server.dart          # :8080
cd flutter_web && flutter run -d chrome
./scripts/run_jaspr.sh                       # API + Jaspr birlikte, :8081
```

Testler: API 7, Flutter 28, Jaspr 9. İki uygulama da API'nin kendisinden üretilen `flutter_web/test/fixtures/home.json` dosyasına karşı test ediliyor.

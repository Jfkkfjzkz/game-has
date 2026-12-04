CLAX V2 — Kullanıcı tarafından sağlanan dosyalardan çıkarılan arşiv

index.html: orijinal tek dosyalık web uygulaması (Base64 gömülü modüller dahil).
src/: 18 V2 Lua modülü; v1/src/: 8 V1 Lua modülü.
v2driver.lua, v2worker.js: orijinal gömülü giriş noktaları.
runtime/: gömülü WASM ve engineSrc içeriği.
original/: gönderilen Wasmoon JS, WAT ve HTML içinden ayrılan frontend JS.
İki HTML yüklemesi bayt düzeyinde aynı olduğundan tek kopya tutuldu.

Kullanım: index.html dosyasını modern bir tarayıcıda açın. Gerekirse dosyaları yerel statik HTTP sunucusuyla servis edin. Üretici kodu değiştirilmedi.

Doğrulama: tüm Base64 alanları strict modda çözüldü; 26 Lua modülü mevcut. JS syntax kontrolü ve WebAssembly.validate başarılı. Bu doğrulama bütün olası girdilerde hatasız çalışmayı garanti etmez. Lisans ve yeniden dağıtım izni doğrulanmadı. Kaynaklar üçüncü taraf kodudur.

Ek doğrulama: gömülü WASM, Wasmoon ile Lua 5.4 olarak başlatıldı; 26 modül ve driver (27 Lua dosyası) load() ile çalıştırılmadan sözdizimi kontrolünden geçti. Tam obfuscation işlemi ve tarayıcı arayüzü uçtan uca test edilmedi.

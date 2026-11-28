# Bloques Neón — IPA sin firmar (iOS)

App iOS mínima (Swift + WKWebView) que carga el juego **Bloques Neón v1.4**
(`BloquesNeon/game/index.html`, HTML idéntico al empaquetado en el APK
v1.4 de Android, SHA-256
`458e87f96da585574fd24dbcf4b755cfaeb4cf2a69af03bbf806f2e5b07c5ce2`).

- Bundle ID: `com.sentinel.neonblocks`
- Orientación: vertical, pantalla completa
- Compilación: GitHub Actions (macOS) con `CODE_SIGNING_ALLOWED=NO`
- El `.ipa` resultante va **sin firmar**; la firma la hace el dueño
  por su cuenta (AltStore/SideStore o su propio certificado).

# Forza Aktarım Programı — Resmi Dağıtım Deposu

Bu depo yalnızca **Vega Yazılım / Forza Aktarım Programı** için kriptografik olarak imzalanmış (RSA-3072-SHA256 + SHA-256) güncelleme ve kurulum paketlerinin müşterilere güvenli dağıtımı amacıyla kullanılır. Kaynak kod içermez.

## Paketler
- **update-manifest.json + ForzaAktarim_Update_vX.Y.Z.zip**: Otomatik güncelleme motoru tarafından dijital imza ve SHA-256 bütünlük doğrulaması yapılarak indirilen resmi güncelleme paketi (**Windows 8.1, Windows 10, Windows 11 ve Windows Server 2012 R2+** uyumlu).
- **ForzaAktarim_Kurulum.exe**: Windows 10 / 11 için tam kurulum sihirbazı.
- **ForzaAktarim_Win81_Kurulum_vX.Y.Z.zip**: Windows 8.1 / Server 2012 R2 sistemlerde ilk kurulum için .NET Framework 4.5 tabanlı kurulum paketi (ForzaSetup.exe).
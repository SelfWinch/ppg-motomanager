<p align="center">
  <img src="assets/banner.png" alt="PPG MotoManager Banner" width="100%">
</p>

<p align="center">
  <a href="https://selfwinch.eu">SelfWinch.eu</a> •
  <a href="https://skytrekking.pl">SkyTrekking</a> •
  <a href="https://xctrack.org">XCTrack</a>
</p>

**PPG MotoManager** to zaawansowany moduł telemetryczny oraz system zabezpieczenia rozruchu (IMMO & SafeStart) przeznaczony do napędów paralotniowych (PPG / PPGG). Moduł przesyła dane w czasie rzeczywistym przez Bluetooth Low Energy (**BLE**) jednocześnie do aplikacji mobilnej oraz nawigacji lotniczej **XCTrack**.

---

## ✨ Główne funkcje

* **Równoległa transmisja BLE (Multi-Client):** Jednoczesna obsługa wielu połączeń Bluetooth LE (np. aplikacja sterująca + **XCTrack**)
* **Telemetria dla XCTrack (`$XCTOD`):** Wysyłanie parametrów pracy silnika co 500 ms (obroty RPM, temperatury EGT i CHT z termopar, rezerwa paliwa, napięcie akumulatora LiPo  i Akumulatora głównego, motogodziny oraz status immobilisera).
* **IMMO SafeStart (Zabezpieczenie przed niekontrolowanym rozruchem):**
  * Automatyczne odcięcie zapłonu w przypadku przekroczenia zadanego progu RPM podczas rozruchu (ochrona przed startem na pełnym gazie).
  * Opcjonalny **Immobiliser** wymagający autoryzacji kodem PIN przez Bluetooth
* **Zdalne gaszenie silnika (`ENGOFF`) i zarządzanie zasilaniem:**
  * Natychmiastowe zgaszenie silnika z poziomu aplikacji mobilnej.
  * Inteligentne auto-wyłączanie modułu przy bezczynności i braku zasilania zewnętrznego oraz ochrona baterii LiPo przed nadmiernym rozładowaniem.
* **Aktualizacje Wi-Fi OTA:** Wbudowany serwer WWW (Access Point) umożliwiający bezprzewodowe wgrywanie nowego firmware'u z telefonu

---

## 📡 Format ramki telemetrycznej (`$XCTOD`)

Moduł nadaje ramki tekstowe na charakterystyce :
\$XCTOD,RPM,TEMP1_EGT,TEMP2_CHT,IN1,IN2,BAT_V,VCC_V,DD:HH:MM:SS,IMMO_STATUS\(\r\\)n

---

## 📡 Opis statusu po miganiu diody LED 

* Czas trwania pojedynczego błysku (50 ms)
* Normalna praca: 1 błysk co 2 s (0,5 Hz) - urządzenie nie podłączone uruchomione 
* Połączono BT: 1 błysk co 1 s (1 Hz)
***** Alarm rozruchu / blokada IMMO: 5 błysków na sekundę (5 Hz)
** IMMO wlaczony, bez BT: dwa błyski co 2 s
** IMMO wlaczony, BT podłączony, ale bez PIN-u: dwa błyski co 1 s
*** IMMO rozbrojony poprawnym PIN-em przez BT: trzy błyski co 1 s
* ciągłe szybkie miganie tryb OTA
  

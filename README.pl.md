# Zero Trust Identity w Microsoft Entra ID

🇬🇧 [English version](README.md)

Zbudowałem w swoim labie ochronę kont w Entra ID, a potem próbowałem ją obejść jako napastnik, który zna **hasło**, a czasem także **kod MFA**. Znalazłem lukę we własnym projekcie: rejestrację nowego passkey chroniły tylko hasło i OTP. Zamknąłem ją i potwierdziłem wynik w logach.

📄 **Pełny raport:** [raport_PL.pdf](raport_PL.pdf) · [report_EN.pdf](report_EN.pdf)

## Wyniki

| Wskaźnik | Przed | W modelu docelowym |
|---|---|---|
| Samo hasło użytkownika, My Apps | wchodzi | zatrzymane |
| Rola Global Administrator (GA) administratora | stała | na żądanie, maks. 1 godzina |
| Aktywacja GA po haśle i zwykłym MFA | możliwa | odrzucona, wymagane phishing-resistant MFA |
| Rejestracja passkey po haśle i OTP | kreator dostępny | odrzucona |
| Alert na użycie konta awaryjnego | brak | po ok. 3–6 min* |
| Alert na zmianę polityk | brak | po ok. 6–7 min |

\* Jeden wpis dotarł z opóźnieniem i dał alert po ok. 34 minutach. Analiza jest w raporcie.

## Architektura

![Droga od logowania do roli administratora](diagram/zero_trust_identity_PL.png)

## Ustalenia

| # | Znalezisko | Severity (ocena własna) | Zabezpieczenie |
|---|---|---|---|
| 1 | Samo hasło wystarczało do wejścia | High | CA01: MFA dla wszystkich |
| 2 | Stała rola GA na koncie administratora | High | PIM: rola na żądanie |
| 3 | Aktywacja GA bez nowego potwierdzenia | High | CA04: phishing-resistant MFA przy każdej aktywacji |
| 4 | **Rejestracja passkey chroniona tylko hasłem i OTP** | High | CA05: phishing-resistant MFA przy rejestracji metod |
| 5 | Stała rola GA na koncie zewnętrznym | High | Rola odebrana |
| 6 | Brak alertu na konta awaryjne | Medium | Alert 1 |
| 7 | Brak alertu na zmianę zabezpieczeń | Medium | Alert 2 |
| 8 | Ryzyko konta pomijane przy zwykłym logowaniu | Medium | CA06: naprawa ryzyka (Report-only) |

## Najważniejsze wnioski

1. **Silna metoda jest tak silna, jak jej rejestracja.** Aktywacja GA wymagała phishing-resistant MFA, ale kreator nowego passkey otwierał się po haśle i OTP. Silnej metody trzeba wymagać i przy użyciu, i przy rejestracji.
2. **MFA to nie to samo co odporność na phishing.** Hasło z wyłudzonym MFA nadal otwierało zwykłe aplikacje, nawet przez Tor.
3. **Zmianę zabezpieczeń potwierdza log, a nie portal.** Stare polityki oceniały część żądań jeszcze kilka minut po wyłączeniu.

## Testy

| Test | Typ | Wynik | Dowód |
|---|---|---|---|
| **Stan początkowy**: Security Defaults włączone, trzy konta ze stałą rolą GA, brak polityk CA. | Inspekcja | PASS | [S01](evidence/S01_security_defaults_przed.png), [S02](evidence/S02_ga_przed.png) |
| **Dwa konta awaryjne**: Passkey na obu kontach, grupa EmergencyAccess wykluczona z każdej polityki. | Rzeczywisty | PASS | [S04](evidence/S04_emergencyaccess.png), [S06](evidence/S06_ca01_wykluczenia.png) |
| **Monitoring kont awaryjnych**: Użycia kont w testach uruchomiły alert, a log pokazuje metodę logowania. | Rzeczywisty | PASS | [S05](evidence/S05_alert_kont_awaryjnych.png), [S22](evidence/S22_alerty_odpalone.png), [S28](evidence/S28_metoda_passkey.png), [S29](evidence/S29_metoda_haslo.png) |
| **Konto testowe**: MFA TEST bez ról, z licencją P2. Używane we wszystkich testach użytkownika. | Inspekcja | PASS | L01, L16 |
| **CA01 MFA dla wszystkich**: Po samym haśle Failure (50074), po MFA Success. | Rzeczywisty | PASS | L16, L17, [S09](evidence/S09_ca01_success.png) |
| **CA02 blokada legacy**: What If wskazuje Block access dla klienta legacy. Prawdziwa blokada: NOT TESTED. | Symulacja | PASS (What If) | [S07](evidence/S07_ca02_klienci.png), [S07b](evidence/S07b_ca02_what_if.png) |
| **CA03 ryzyko logowania**: Logowanie przez Tor: ryzyko medium, potem high, CA03 pasuje. Egzekwowanie: NOT TESTED. | Report-only | PASS (Report-only) | L10, L11, [S08](evidence/S08_ca03_ryzyko.png), [S19](evidence/S19_ca03_report_only.png), [S20](evidence/S20_ryzyko_detekcje.png), [S20c](evidence/S20c_szczegoly_detekcji.png) |
| **Przełączenie na CA**: Polityki obejmują użytkowników, konta awaryjne pozostają poza nimi. | Rzeczywisty | PASS | L01, L04, [S10](evidence/S10_breakglass_poza_ca.png), [S24](evidence/S24_stan_koncowy_ca.png) |
| **PIM dla administratora**: Bez aktywacji brak dostępu (401). Po aktywacji zmiana konta przeszła i jest w audycie. | Rzeczywisty | PASS | [S11a](evidence/S11a_eligible.png), [S11b](evidence/S11b_audyt_pim.png), [S11c](evidence/S11c_bez_roli_brak_dostepu.png), [S11d](evidence/S11d_zmiana_w_audycie.png) |
| **CA04 phishing-resistant MFA przy aktywacji GA**: Hasło i zwykłe MFA: Failure. Passkey: Success. | Rzeczywisty | PASS | [S12](evidence/S12_ca04_tylko_passkey.png), [S13](evidence/S13_ca04_failure.png), [S14](evidence/S14_ca04_success.png), [S25](evidence/S25_rola_ga_ustawienia.png) |
| **CA05 rejestracja metod**: Hasło i OTP: przed zmianą otwierał się kreator, po niej Failure (53003). Passkey: Success. | Rzeczywisty | PASS | L12, L14, L20, [S15](evidence/S15_przed_ca05_rejestracja.png), [S15b](evidence/S15b_passkey_dodany_28_12.png), [S16](evidence/S16_po_ca05_blokada.png), [S17](evidence/S17_ca05_failure.png), [S17b](evidence/S17b_ca05_kod_53003.png), [S18](evidence/S18_ca05_success_passkey.png) |
| **CA06 ryzyko konta**: Konto z ryzykiem High: User action required. Egzekwowanie: NOT TESTED. | Report-only | PASS (Report-only) | L17, [S20b](evidence/S20b_ryzyko_konta.png), [S21](evidence/S21_ca06_report_only.png) |
| **Alert 2: zmiana zabezpieczeń**: Wykrył utworzenie CA05 i wyłączenie sześciu polityk. | Rzeczywisty | PASS | Z01, Z05–Z10, [S22](evidence/S22_alerty_odpalone.png), [S23](evidence/S23_mail_alertu_2.png) |
| **Rollback**: Logowanie oceniają Security Defaults, polityki usunięte. | Rzeczywisty | PASS | L21, Z18–Z25, [S26](evidence/S26_ga_po.png), [S27](evidence/S27_security_defaults_po.png) |

S to zrzut, L wiersz [wyciągu z logowań](evidence/wyciag_logowania.csv), Z wiersz [wyciągu ze zmian](evidence/wyciag_zmiany.csv). PASS dotyczy przebiegu zaobserwowanego w labie.

**Czego nie sprawdziłem:**

- rejestracji nowego passkey po haśle i OTP do samego końca: zatrzymałem się w kreatorze, więc nie przeszedłem całej drogi aż do roli GA
- prawdziwej blokady klienta legacy: CA02 tylko w What If
- egzekwowania polityk ryzyka: CA03 (ok. doby) i CA06 (ok. 20 minut) działały w Report-only
- przejęcia sesji: opisuję je jako ryzyko, nie jako wykonany test

## Zakres

- Prywatny tenant Entra ID z trialem P2, subskrypcja Azure, Log Analytics
- 6 polityk Conditional Access, PIM z authentication context, passkey, 2 konta awaryjne, 2 alerty
- Prawdziwe logowania, w tym przez sieć Tor
- 28–29 grudnia 2026. Po testach konfiguracja została wycofana, a tenant chronią Security Defaults

## Powiązane ćwiczenia

Wcześniejsze laby z grudnia 2026. Ich dowody nie są częścią tego repozytorium.

| Temat | Typ | Wynik |
|---|---|---|
| Phishing-resistant MFA przy dostępie do zasobów | Rzeczywisty | PASS |
| PIM z authentication context dla roli Global Reader | Rzeczywisty | PASS |
| Zgody OAuth: nadanie, cofnięcie, odmowa ponownej zgody | Rzeczywisty | PASS |
| Access Reviews | Rzeczywisty | Częściowo: decyzje podjęte, końcowy efekt niepotwierdzony |

## Pliki

| Folder | Zawartość |
|---|---|
| [policies/](policies) | Sześć polityk Conditional Access w JSON |
| [kql/](kql) | Reguły alertów i zapytania do analizy logowań |
| [diagram/](diagram) | Diagram w PNG i do edycji w draw.io |
| [evidence/](evidence) | Zrzuty i wyciągi z logów |

Identyfikatory (adresy IP, nazwy kont w domenie, ID tenanta i subskrypcji, dane osobowe) usunąłem celowo. Zakryte pola wynikają z anonimizacji, a nie z konfiguracji. Pełne eksporty logów nie są publikowane.

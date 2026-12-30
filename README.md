# Zero Trust Identity in Microsoft Entra ID

🇵🇱 [Wersja polska](README.pl.md)

I built identity protection in my own Entra ID lab, then tried to bypass it as an attacker who knows the **password** and sometimes the **MFA code** as well. I found a gap in my own design: registering a new passkey was protected only by a password and OTP. I closed it and confirmed the result in the logs.

📄 **Full report:** [report_EN.pdf](report_EN.pdf) · [raport_PL.pdf](raport_PL.pdf)

## Results

| Metric | Before | In the target model |
|---|---|---|
| User password only, My Apps | gets in | stopped |
| Administrator's Global Administrator (GA) role | permanent | on demand, up to 1 hour |
| GA activation with a password and standard MFA | possible | denied, phishing-resistant MFA required |
| Registering a passkey with a password and OTP | wizard opens | denied |
| Alert when an emergency account is used | none | in about 3–6 min* |
| Alert when a policy is changed | none | in about 6–7 min |

\* One record arrived late and raised an alert after about 34 minutes. The report explains it.

## Architecture

![The path from sign-in to the administrator role](diagram/zero_trust_identity_EN.png)

## Findings

| # | Finding | Severity (own assessment) | Control |
|---|---|---|---|
| 1 | A password alone was enough to get in | High | CA01: MFA for all users |
| 2 | Permanent GA role on the administrator account | High | PIM: role on demand |
| 3 | GA activation without a new verification | High | CA04: phishing-resistant MFA at every activation |
| 4 | **Passkey registration protected only by a password and OTP** | High | CA05: phishing-resistant MFA to register methods |
| 5 | Permanent GA role on an external account | High | Role removed |
| 6 | No alert on emergency accounts | Medium | Alert 1 |
| 7 | No alert on changes to security controls | Medium | Alert 2 |
| 8 | User risk ignored at a normal sign-in | Medium | CA06: risk remediation (Report-only) |

## Key takeaways

1. **A strong method is only as strong as its registration.** GA activation required phishing-resistant MFA, but the wizard for a new passkey opened after a password and OTP. A strong method has to be required both when it is used and when it is registered.
2. **MFA is not the same as phishing resistance.** A password with phished MFA still opened regular apps, even through Tor.
3. **The log confirms a security change, not the portal.** Old policies still evaluated some requests several minutes after they were disabled.

## Tests

| Test | Type | Result | Evidence |
|---|---|---|---|
| **Initial state**: Security Defaults on, three accounts with a permanent GA role, no CA policies. | Inspection | PASS | [S01](evidence/S01_security_defaults_przed.png), [S02](evidence/S02_ga_przed.png) |
| **Two emergency accounts**: passkeys on both, the EmergencyAccess group excluded from every policy. | Real event | PASS | [S04](evidence/S04_emergencyaccess.png), [S06](evidence/S06_ca01_wykluczenia.png) |
| **Emergency account monitoring**: use of the accounts in tests raised the alert, and the log shows the sign-in method. | Real event | PASS | [S05](evidence/S05_alert_kont_awaryjnych.png), [S22](evidence/S22_alerty_odpalone.png), [S28](evidence/S28_metoda_passkey.png), [S29](evidence/S29_metoda_haslo.png) |
| **Test account**: MFA TEST without roles, with a P2 licence. Used in all user tests. | Inspection | PASS | L01, L16 |
| **CA01 MFA for all users**: Failure after the password alone (50074), Success after MFA. | Real event | PASS | L16, L17, [S09](evidence/S09_ca01_success.png) |
| **CA02 block legacy authentication**: What If shows Block access for a legacy client. Real block: NOT TESTED. | Simulation | PASS (What If) | [S07](evidence/S07_ca02_klienci.png), [S07b](evidence/S07b_ca02_what_if.png) |
| **CA03 sign-in risk**: sign-in through Tor, risk medium, then high, CA03 matches. Enforcement: NOT TESTED. | Report-only | PASS (Report-only) | L10, L11, [S08](evidence/S08_ca03_ryzyko.png), [S19](evidence/S19_ca03_report_only.png), [S20](evidence/S20_ryzyko_detekcje.png), [S20c](evidence/S20c_szczegoly_detekcji.png) |
| **Switch to CA**: the policies cover users, the emergency accounts stay outside them. | Real event | PASS | L01, L04, [S10](evidence/S10_breakglass_poza_ca.png), [S24](evidence/S24_stan_koncowy_ca.png) |
| **PIM for the administrator**: no access without activation (401). After activation a user change succeeded and is in the audit log. | Real event | PASS | [S11a](evidence/S11a_eligible.png), [S11b](evidence/S11b_audyt_pim.png), [S11c](evidence/S11c_bez_roli_brak_dostepu.png), [S11d](evidence/S11d_zmiana_w_audycie.png) |
| **CA04 phishing-resistant MFA at GA activation**: password and standard MFA: Failure. Passkey: Success. | Real event | PASS | [S12](evidence/S12_ca04_tylko_passkey.png), [S13](evidence/S13_ca04_failure.png), [S14](evidence/S14_ca04_success.png), [S25](evidence/S25_rola_ga_ustawienia.png) |
| **CA05 method registration**: password and OTP: the wizard opened before the change, Failure (53003) after it. Passkey: Success. | Real event | PASS | L12, L14, L20, [S15](evidence/S15_przed_ca05_rejestracja.png), [S15b](evidence/S15b_passkey_dodany_28_12.png), [S16](evidence/S16_po_ca05_blokada.png), [S17](evidence/S17_ca05_failure.png), [S17b](evidence/S17b_ca05_kod_53003.png), [S18](evidence/S18_ca05_success_passkey.png) |
| **CA06 user risk**: account at High risk: User action required. Enforcement: NOT TESTED. | Report-only | PASS (Report-only) | L17, [S20b](evidence/S20b_ryzyko_konta.png), [S21](evidence/S21_ca06_report_only.png) |
| **Alert 2: security control changes**: detected the creation of CA05 and the disabling of six policies. | Real event | PASS | Z01, Z05–Z10, [S22](evidence/S22_alerty_odpalone.png), [S23](evidence/S23_mail_alertu_2.png) |
| **Rollback**: sign-ins are evaluated by Security Defaults, policies deleted. | Real event | PASS | L21, Z18–Z25, [S26](evidence/S26_ga_po.png), [S27](evidence/S27_security_defaults_po.png) |

S is a screenshot, L a row in the [sign-in extract](evidence/wyciag_logowania.csv), Z a row in the [change extract](evidence/wyciag_zmiany.csv). PASS refers to what was observed in the lab.

**Not tested:**

- registering a new passkey after a password and OTP all the way to the end: I stopped at the wizard, so I did not walk the whole path to the GA role
- a real block of a legacy client: CA02 only in What If
- enforcement of the risk policies: CA03 (about a day) and CA06 (about 20 minutes) ran in Report-only
- session theft: I describe it as a risk, not as a test I ran

## Scope

- Private Entra ID tenant with a P2 trial, Azure subscription, Log Analytics
- 6 Conditional Access policies, PIM with authentication context, passkeys, 2 emergency accounts, 2 alerts
- Real sign-ins, including through the Tor network
- 28–29 December 2026. The configuration was rolled back after the tests, and Security Defaults protect the tenant

## Related labs

Earlier labs from December 2026. Their evidence is not part of this repository.

| Topic | Type | Result |
|---|---|---|
| Phishing-resistant MFA for access to resources | Real event | PASS |
| PIM with authentication context for the Global Reader role | Real event | PASS |
| OAuth consent: grant, revocation, denied re-consent | Real event | PASS |
| Access Reviews | Real event | Partial: decisions made, final effect not confirmed |

## Files

| Folder | Contents |
|---|---|
| [policies/](policies) | Six Conditional Access policies in JSON |
| [kql/](kql) | Alert rules and queries for sign-in analysis |
| [diagram/](diagram) | Diagram as PNG and editable draw.io |
| [evidence/](evidence) | Screenshots and log extracts |

Identifiers (IP addresses, account domain names, tenant and subscription IDs, personal data) were removed on purpose. Covered fields result from anonymisation, not from the configuration. Full log exports are not published.

# Integritetspolicy - UBF Utskick

**Senast uppdaterad:** 28 december 2026 (gäller version 1.26.0 och senare)

[In English](privacy_policy.md)

## Översikt

UBF Utskick är ett Chrome-tillägg utvecklat för Utbildningsförvaltningen Göteborgs Stad (UBF). Med det skickar skolpersonal SMS och e-post till eleverna i en klass. Tillägget öppnas i Chromes sidopanel. Användaren väljer skola, klass och kanal (SMS eller e-post) och skriver ett meddelande. Tillägget skickar sedan ett personligt meddelande till varje elev som har ett privat mobilnummer eller en privat e-postadress i Göteborgs Stads masterdata (MMD).

Användaren kan utgå från en mall. Mallarna skrivs av UBF:s administratörer, antingen för alla skolor eller för en skola.

Användaren kan också skicka inloggningsuppgifter till nya elever, med ett kalkylblad med användarnamn och lösenord och en inloggningsmall som UBF:s administratörer har skrivit.

Bara personal med behörighet till skolan, enligt UBF Auth API, kan använda tillägget.

## Vilken data samlas in?

**Om den inloggade användaren:**
- E-postadress, via Google-scopen `openid`, `email` och `profile` (för inloggningen). Tillägget visar och sparar inte användarens namn eller profilbild
- Roll och de skolor användaren har behörighet till, som UBF Auth API avgör utifrån medlemskap i Google-grupper (för behörighetskontrollen)

**Om skolor och klasser, från UBF Data API:**
- Skolkoder och skolnamn, och skolans klasser (gruppnamn, gruppens e-postadress, beskrivning och antal medlemmar). Inga personuppgifter

**Mallar, från UBF:s mall-tjänst (`ubf-messaging-templates`):**
- De gemensamma mallarna och mallarna för vald skola: namn och text per kanal. Mallarna skrivs av UBF:s administratörer och innehåller inga personuppgifter, bara variabler som `{förnamn}`. Vem som skrev eller ändrade en mall följer inte med till tillägget

**Om eleverna i vald klass, från Google Workspace (via UBF Shared Workspace API):**
- Namn och skolans e-postadress för klassens medlemmar. Bara elever blir mottagare, och personal i gruppen räknas bort

**Om eleverna, från MMD005 och MMD006 (Göteborgs Stads masterdata):**
- Elevens privata mobilnummer och privata e-postadress

**Från ett kalkylblad som användaren väljer (valfritt, bara vid utskick av inloggningsuppgifter):**
- Varje elevs e-postadress, användarnamn och lösenord, ur en Excel-fil (`.xlsx`) som användaren väljer på sin egen dator

**Som tjänsten skapar:**
- En utskickslogg och dagliga räknare (se "Var lagras data?")

## Vilken data samlas INTE in?

- Ingen webbhistorik och inget innehåll från webbsidor. Tillägget har inga värdbehörigheter och kan inte läsa någon webbsida
- Inga cookies
- Ingen användningsstatistik. Tillägget har ingen Google Analytics eller annan statistik
- Ingen meddelandetext och inga inloggningsuppgifter i utskicksloggen
- Inga personnummer

## Hur används data?

Data används **endast** för:
- **Inloggning:** Tillägget hämtar en Google-token via `chrome.identity` och byter den mot en token från UBF Auth API (`auth.digitalsupport.nu`). Bara den token skickas till tilläggets Cloud Functions, aldrig Google-tokenen.
- **Val av mottagare:** Skolor och klasser visas i sidopanelen. När användaren väljer en klass hämtar Cloud Functions medlemmarnas namn och skolans e-postadresser, och slår upp elevernas privata mobilnummer och e-postadresser i MMD005 och MMD006. Resultatet visas i sidopanelen och sparas inte i backend.
- **Mallar:** När användaren väljer en skola hämtar tillägget, via sina Cloud Functions, de gemensamma mallarna och mallarna för den skolan. Andra skolors mallar hämtas aldrig. För det byter Cloud Functions användarens token hos UBF Auth API (`auth.digitalsupport.nu`) mot en kortlivad token som bara får läsa mallar, och mall-tjänsten kontrollerar användarens skolbehörighet på nytt. Användaren kan välja en mall som utgångspunkt och ändra texten innan den skickas. Mallarna hålls i webbläsarens minne i cirka 10 minuter och sparas inte i webbläsaren. Malltexterna loggas inte.
- **Utskick:** För varje elev fyller tillägget i meddelandet och e-postens ämne (till exempel förnamn, efternamn, skola och datum) och skickar det via Cloud Functions till Infobip, som levererar SMS:et eller e-posten. Vid utskick av inloggningsuppgifter fyller Cloud Functions i meddelandet i stället (se nedan). SMS skickas med avsändarnamnet "UBF" följt av skolkoden, och e-post från `noreply@educ.goteborg.se`.
- **Inloggningsuppgifter:** Kalkylbladet läses bara i webbläsaren, och filen laddas aldrig upp. När filen är validerad väljer användaren en inloggningsmall. Inloggningsmallarna skapas bara av UBF:s administratörer, och texten går inte att ändra i tillägget. För varje mottagare skickar tillägget mallens id och mottagarens namn, användarnamn, e-postadress och lösenord till Cloud Functions. Cloud Functions hämtar mallen från mall-tjänsten, sätter in uppgifterna på servern och skickar meddelandet till Infobip. Inloggningsuppgifterna passerar Cloud Functions, men de sparas inte och loggas aldrig: loggarna innehåller bara mallens id, antal, status och felkoder. Lösenorden visas aldrig i sidopanelen.
- **Utskicksrapport:** Efter utskicket kan användaren ladda ner en PDF med varje mottagares namn, kontaktuppgiften som användes och status. Rapporten skapas i webbläsaren och sparas på användarens dator. Tjänsten sparar den inte.
- **Dagsgränser:** Varje användare får skicka högst 2 000 SMS och 2 000 e-postmeddelanden, och slå upp högst 4 000 elever i MMD, per dag.
- **Utskickslogg:** Varje skickat meddelande loggas (se nedan), för spårbarhet och felsökning.

## Var lagras data?

| Lagring | Data | Lagringstid |
|---------|------|-------------|
| **Webbläsaren (`chrome.storage.local`)** | Refresh-token från UBF Auth API | Tills sessionen går ut eller tillägget tas bort |
| **Webbläsaren (minnet)** | Access-token, skolor och klasser, mallar, mottagare med privata kontaktuppgifter, kalkylbladets inloggningsuppgifter och meddelandet | Medan sidopanelen är öppen. Mallarna hämtas på nytt efter cirka 10 minuter |
| **Webbläsaren (`localStorage`)** | Valet av ljust eller mörkt läge | Tills tillägget tas bort |
| **Firestore** `smsLogs` och `emailLogs` (Google Cloud-projektet `ubf-message-dispatcher`) | En post per skickat meddelande: avsändarens e-postadress, SMS-avsändarnamnet eller e-postavsändaren, antal mottagare, tid, Infobips bulk-id (SMS), antal lyckade och misslyckade leveranser (e-post) och inloggningsmallens id när inloggningsuppgifter skickades. Ingen meddelandetext, inga inloggningsuppgifter och ingen mottagare | 12 månader, sedan raderas posten automatiskt |
| **Firestore** (samma projekt, ett dokument per användare) | Användarens e-postadress och per kanal (SMS, e-post och uppslag i MMD) antal i dag, datum och senaste uppdatering | Räknarna börjar om varje dag. Dokumentet raderas automatiskt 12 månader efter senaste uppdateringen |
| **Cloud Logging** | Händelser per anrop, med bara antal, mallarnas id, status och felkoder. Mottagarnas adresser och telefonnummer, inloggningsuppgifter, malltexter och meddelandetexter loggas inte | Enligt projektets lagringstid för loggar |

Om utskicksloggen:
- Tillägget skickar ett meddelande i taget, så varje post gäller ett meddelande. Posten säger vem som skickade, hur många och när, men inte till vem eller vad.
- Varje post och varje dokument med dagsräknare får en utgångstid 12 månader fram, och Firestore raderar det automatiskt efter den tiden, normalt inom ett dygn.
- Poster som skrevs före ändringen i december 2026 innehöll de första 150 tecknen av meddelandet. Den texten togs bort ur alla poster den 9 december 2026, och posterna fick en utgångstid 12 månader efter att de skrevs, så de raderas automatiskt på samma sätt.
- Bara projektets ägare och tjänstens egna tjänstekonton kan läsa utskicksloggen och dagsräknarna. Varken tillägget eller Cloud Functions läser utskicksloggen, och tillägget kan inte nå Firestore.

Google-tokenen cachas av Chrome (`chrome.identity`). Kontaktuppgifter från MMD och inloggningsuppgifter från kalkylbladet sparas inte i backend. Inloggningsuppgifter för MMD, Infobip, UBF Data API och UBF Shared Workspace API finns bara i Cloud Functions och når aldrig tillägget.

## Tredje part

| Tjänst | Syfte | Data som skickas |
|--------|-------|------------------|
| **Google Identity (`chrome.identity`)** | Inloggning med Google Workspace | Sköts av Chrome |
| **UBF Auth API** (`auth.digitalsupport.nu`, Google Cloud) | Autentisering, roll och skolbehörighet | Google-token |
| **UBF Utskicks Cloud Functions** (Google Cloud, europe-north1) | Tilläggets backend | Token från UBF Auth API, vald skola och klass, elevernas e-postadresser i skolan, och varje meddelande med mottagare och text. Vid utskick av inloggningsuppgifter: inloggningsmallens id och per mottagare namn, användarnamn, e-postadress och lösenord, som aldrig loggas |
| **UBF Auth API, tokenbytet** (`auth.digitalsupport.nu`, anropas av Cloud Functions) | En kortlivad token som bara får läsa mallar, också en inloggningsmall vid utskicket | Användarens token för UBF Utskick och Cloud Functions eget Google-id-token |
| **UBF:s mall-tjänst** (`ubf-messaging-templates`, Google Cloud, europe-north1, anropas av Cloud Functions) | De gemensamma mallarna och mallarna för vald skola | Skolkod, mallens id vid utskick av inloggningsuppgifter, och den kortlivade tokenen, som bär användarens e-postadress, roll och skolor. Inga inloggningsuppgifter och inga mottagare |
| **UBF Data API** (Göteborgs Stad, anropas av Cloud Functions) | Skolor och klasser | Skolkod |
| **UBF Shared Workspace API** (Göteborgs Stad, anropas av Cloud Functions) | Klassmedlemmarnas namn och e-postadresser i skolan | Gruppens e-postadress, medlemmarnas e-postadresser |
| **MMD005 och MMD006** (Göteborgs Stad, anropas av Cloud Functions) | Elevernas privata mobilnummer och e-postadresser | Elevernas e-postadresser i skolan, person-id i MMD |
| **Infobip** (anropas av Cloud Functions) | Leverans av SMS och e-post | Mottagarens telefonnummer eller e-postadress, avsändarnamn, ämne och hela meddelandetexten, också inloggningsuppgifter när sådana skickas |

E-post skickas via Infobip, inte via användarens Gmail, så meddelandena hamnar inte i användarens Skickat. All kommunikation sker krypterat via HTTPS. Ingen data säljs eller delas med andra.

## Behörigheter

Tillägget begär följande behörigheter:
- **identity:** För inloggning med Google Workspace (scopen `openid`, `email` och `profile`) och UBF Auth API
- **storage:** För att hålla användaren inloggad mellan sessioner
- **sidePanel:** För att visa gränssnittet i Chromes sidopanel

Tillägget begär inga värdbehörigheter och kan inte läsa eller ändra webbsidor. Kortkommandot Alt+U öppnar sidopanelen.

Tillägget kan bara ansluta till följande adresser (`connect-src` i manifestets Content Security Policy):
- **`https://auth.digitalsupport.nu`:** UBF Auth API, för inloggningen
- **`https://europe-north1-ubf-message-dispatcher.cloudfunctions.net`:** Tilläggets Cloud Functions

Tillägget ansluter aldrig direkt till mall-tjänsten. Mallarna hämtas av Cloud Functions.

## Behörighetskontroll

- Tillägget är begränsat till personal
- Autentiseringen sköts via Google Workspace och UBF Auth API
- Vilka skolor en användare får skicka till styrs av medlemskap i Google-grupper, och Cloud Functions kontrollerar det vid varje anrop
- Mall-tjänsten kontrollerar användarens skolbehörighet på nytt, och bara UBF:s administratörer kan skapa eller ändra mallar

## Dina rättigheter

Som registrerad har du rätt att:
- Begära information om vilka uppgifter som behandlas
- Begära rättelse av felaktiga uppgifter
- Begära radering av uppgifter (kontakta systemansvarig)

Användare kan ta bort tillägget när som helst och återkalla dess åtkomst i inställningarna för sitt Google-konto.

## Kontakt

Frågor om policyn besvaras av Utbildningsförvaltningen Göteborgs Stad.

## Ändringar

Vi kan uppdatera denna policy vid behov. Ändringar publiceras på denna sida.

---

**Utvecklare:** Utbildningsförvaltningen Göteborgs Stad  
**Support:** [ServiceNow - UBF](https://intraservice.service-now.com/ubf)

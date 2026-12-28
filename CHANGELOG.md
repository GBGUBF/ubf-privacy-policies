# Changelog

Alla viktiga ändringar i detta projekt dokumenteras i denna fil.

## [1.2.1] - 2026-12-28

### Fixar
- Rätta dagsgränserna i integritetspolicyn för UBF Utskick, på engelska och svenska, till 2 000 SMS, 2 000 e-postmeddelanden och 4 000 uppslag i MMD per användare och dag, som i Utskicks Functions 1.4.2 (ubf-message-dispatcher 1.26.7)

## [1.2.0] - 2026-12-19

### Nya funktioner
- Lägg till en svensk version av integritetspolicyn för UBF Utskick (ubf-message-dispatcher), `ubf-message-dispatcher/privacy_policy_sv.md`, med länkar mellan den svenska och den engelska versionen

### Fixar
- Rätta integritetspolicyn för UBF Utskick så att den stämmer med tillägget från och med 1.26.0: mallarna för SMS och e-post, som hämtas via tilläggets Cloud Functions från UBF:s mall-tjänst (`ubf-messaging-templates`, europe-north1), bara de gemensamma och den valda skolans, och tokenbytet hos UBF Auth API mot en kortlivad token som bara får läsa mallar. Inloggningsuppgifterna ur kalkylbladet sätts in i den valda inloggningsmallen av Cloud Functions på servern, i stället för av tillägget. De sparas inte och loggas aldrig, och loggarna har bara mallens id, antal, status och felkoder. "Prefilled message text" är borttaget
- Lägg till tokenbytet och mall-tjänsten som mottagare, inloggningsmallens id i utskicksloggen och mallarna i webbläsarens minne i cirka 10 minuter

## [1.1.9] - 2026-12-16

### Fixar
- Rätta platsuppgifterna i integritetspolicyn för Alma (ubf-chatbot-clients) så att de stämmer med backend från och med 3.3.0: Gemini och uppläsningen använder Googles EU-multiregion, där behandlingen enligt Google sker inom EU, i stället för global endpoint och us-central1 i USA
- Lägg till att DLP och sökningen i webbplatser och skolornas kunskapsbibliotek (Vertex AI Search) använder Googles globala endpoint, så att Google kan behandla uppgifterna utanför EU, och att sökningen i referensdokument sker i EU

## [1.1.8] - 2026-12-15

### Fixar
- Rätta integritetspolicyn för UBF Klasslistor (ubf-student-list-generator) så att den stämmer med tillägget från och med 1.20.0: klasslistorna sparas inte i någon databas eller i webbläsaren, och cachen i Firestore, den dagliga synken och inloggningsstatusen som sparades i en timme är borttagna ur texten. Refresh-tokenet i `chrome.storage.local`, sessionen som upphör efter 8 timmar utan användning och senast 7 dagar från inloggningen, installations-id:t och temat är tillagda. Tillägget har ingen utloggning, eftersom inloggningen följer Chrome-profilen
- Lägg till användningsstatistiken i Google Analytics 4 med händelserna och vad de innehåller, uppgifterna om den inloggade användaren, exportformaten och deras innehåll, de tekniska loggarna i 30 dagar, där e-postadresserna i en klass kan förekomma, och säkerhetskopian av den raderade Firestore-cachen
- Lägg till UBF Auth API, tilläggets Cloud Functions, UBF Data Platform, UBF Shared Workspace API, Google Analytics 4 och Cloud Storage som mottagare, och ta bort Google Drive API, som tillägget inte anropar. Skilj Chrome-behörigheterna från OAuth-behörigheterna och lista adresserna i manifestets CSP

## [1.1.7] - 2026-12-15

### Fixar
- Rätta integritetspolicyn för Alma (ubf-chatbot-clients) så att den stämmer med tillägget från och med 2.0.0: refresh-tokenet finns kvar när Chrome startas om, och sessionen upphör efter 7 dagar utan användning och senast 30 dagar från inloggningen. Tillägget har ingen utloggning, eftersom inloggningen följer Chrome-profilen. Google Fonts är borttaget ur tredje parter och adresserna, eftersom typsnittet ligger i tillägget. E-postadressen visas inte längre, bara förnamnet ur den. Temat sparas bara när användaren har valt ljust eller mörkt
- Rätta röstinmatningen (texten hamnar i inmatningsfältet och skickas först när användaren skickar den), adressen till skolans logotyp (skolans kod eller ett förkortat skolnamn) och vad UBF Auth API tar emot (också refresh-tokenet). Lägg till Firestore-databasen `auth-sessions` i UBF Auth API, som sparar e-postadress, Google-id och sessionstider i högst 30 dagar och gruppmedlemskap i 24 timmar, i lagringstabellen

## [1.1.6] - 2026-12-12

### Fixar
- Rätta integritetspolicyn för Alma (ubf-chatbot-clients) så att den stämmer med tillägget från och med 1.26.3: markerad text från "Fråga Alma" sparas i `chrome.storage.session`, bara i minnet, i stället för i `chrome.storage.local`. Den raderas när den har skickats, töms när webbläsaren stängs och slängs i stället för att skickas om användaren är utloggad, och text som äldre versioner lämnade i `chrome.storage.local` tas bort när panelen öppnas. Googles favicon-tjänst (`www.google.com/s2/favicons`) är borttagen ur tredje parter och adresserna, eftersom tillägget bara visar bundlade ikoner och ett monogram för okända domäner

## [1.1.5] - 2026-12-12

### Fixar
- Rätta integritetspolicyn för Alma (ubf-chatbot-clients) så att den stämmer med tillägget v1.26.2 och backend v3.0.1: refresh-token och markerad text i `chrome.storage.local`, temat i `localStorage`, behörigheten `contextMenus` och "Fråga Alma", röstinmatningen via Chromes taligenkänning, uppläsningen, tummen upp och ner, utskickskorten för administratörer och PDF-exporten. Lagringen beskrivs som den är: samtalen i Firestore `conversations` raderas ett dygn efter senaste meddelandet, användarkontexten cachas i ubf-auth-api, interaktionsloggen ligger 30 dagar i Cloud Logging och 12 månader i BigQuery, och maskeringen av personnummer och hälsouppgifter gäller från 10 december 2026. Tredje parter som saknades är tillagda (bland annat Gemini med global endpoint, text-till-tal i us-central1, DLP, Vertex AI Search, UBF MCP, UBF Messaging och Infobip, Google Fonts, Googles favicon-tjänst och Cloud Storage). Firestore `chatLogs` med 90 dagars lagring, Gmail API, profilbilden och påståendet om Cloud Run IAM, som inte stämmer, är borttagna
- Rätta lagringstiden i Almas användarvillkor och supportsida: samtalen raderas efter ungefär ett dygn och interaktionsloggen efter 12 månader, i stället för 90 dagar

## [1.1.4] - 2026-12-10

### Fixar
- Rätta integritetspolicyn för UBF Appbutik (ubf-appstore): installationsloggen i Firestore sparas i 12 månader och gallras sedan automatiskt, i stället för att sparas utan lagringstid. Gäller från Appbutiken 1.9.0 (functions 1.2.0) med TTL-policyn i Firestore

## [1.1.3] - 2026-12-09

### Fixar
- Rätta integritetspolicyn för UBF Utskick (ubf-message-dispatcher) så att den stämmer med tillägget v1.23.1 och dess Cloud Functions: utskicksloggen i Firestore (`smsLogs` och `emailLogs`) utan meddelandetext, gallringen av loggen och dagsräknarna efter 12 månader, vem som kan läsa dem, e-post via Infobip i stället för Gmail API, MMD005 och MMD006 som källa i drift, utskick av inloggningsuppgifter, PDF-rapporten, lagringen i webbläsaren och förklaringar av behörigheterna och adresserna i manifestet. Mallarna, lagringen av elevdata i Firestore, den dagliga synken och Google Analytics, som tillägget inte har, är borttagna
- Lägg till UBF Utskick i dokumenttabellen i README
- Utskicksloggens äldre poster har inte längre någon meddelandetext och gallras efter 12 månader, efter engångsjobbet 2026-12-09

## [1.1.2] - 2026-12-09

### Fixar
- Rätta integritetspolicyn för UBF Adminverktyg (ubf-admin-console) så att den stämmer med tillägget v1.18.0: behörigheterna `activeTab` och `scripting` och värdbehörigheten för ServiceNow (`contextMenus` borttagen), läsningen av ServiceNow-sidan och MMD-uppslaget, Limbo-verktyget, inloggningen via UBF Auth API, Firestore-samlingarna, e-posten via Infobip, lagringen i webbläsaren och loggarnas pseudonymer. Organisationsöversikten, cachen av organisationsdata och Gmail API, som tillägget inte längre har, är borttagna

## [1.1.1] - 2026-12-09

### Fixar
- Rätta integritetspolicyn för UBF Appbutik (ubf-appstore) så att den stämmer med tillägget v1.8.0: installationsloggen i Firestore och vad den innehåller, inloggningen via UBF Auth API, gruppmedlemskap via UBF Shared Workspace API, lagringen i webbläsaren och att namn och profilbild inte visas
- Lägg till UBF Appbutik i dokumenttabellen i README

## [1.1.0] - 2026-08-04

### Nya dokument
- Lägg till Terms of Service för Alma (ubf-chatbot-clients)
- Lägg till Support-sida för Alma (ubf-chatbot-clients)

### Förbättringar
- Uppdatera README med komplett dokumenttabell och struktur

## [1.0.0] - 2026-05-12

### Första release
- Privacy Policy för Alma (ubf-chatbot-clients)
- Privacy Policy för UBF Adminverktyg
- Privacy Policy för UBF Klasslistor
- Privacy Policy och Terms of Service för UBF Auth API

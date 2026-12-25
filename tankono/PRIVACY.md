# Zásady ochrany osobních údajů – Ceny paliv pro Tank ONO

*Účinné od 25. 12. 2026* · [English version below](#privacy-policy--ceny-paliv-pro-tank-ono)

Aplikace **Ceny paliv pro Tank ONO** („aplikace“) je neoficiální aplikace, která zobrazuje ceny paliv a čerpací stanice sítě Tank ONO. Není oficiální aplikací sítě Tank ONO a není s jejím provozovatelem nijak spojena. Podrobnosti viz [Upozornění](DISCLAIMER.md).

Aplikace je navržena tak, aby o vás zpracovávala co nejméně údajů: nemá registraci ani uživatelské účty, nezobrazuje reklamy, nepoužívá analytické nástroje a žádné údaje neprodává.

## Kdo údaje zpracovává

Správce: **Martin Kopecký**, kontakt: **contact@thekrew.app**

## Jaké údaje se zpracovávají

### Poloha zařízení
Pokud k tomu dáte svolení, aplikace zjistí přibližnou nebo přesnou polohu vašeho zařízení, aby mohla seřadit čerpací stanice podle vzdálenosti. **Výpočet probíhá pouze ve vašem telefonu – poloha se nikam neodesílá ani neukládá.** Polohu zjišťuje systém Android pomocí služeb Google Play; na jejich zpracování se vztahují [zásady ochrany soukromí společnosti Google](https://policies.google.com/privacy). Svolení můžete kdykoli odebrat v nastavení telefonu; aplikace pak stanice řadí podle abecedy.

### Nastavení aplikace
Vaše zvolené palivo, měna a filtr stanic se ukládají pouze ve vašem telefonu, aby se při dalším spuštění zobrazily stejně. Smažete je odinstalováním aplikace nebo vymazáním jejích dat.

### Komunikace se serverem
Aplikace stahuje ceny a seznam stanic ze serveru ono-api.thekrew.app, který běží u společnosti Hetzner Online GmbH v Německu (EU). Při každém požadavku server přirozeně vidí **IP adresu** vašeho zařízení. Ta se:
- krátkodobě drží v paměti serveru kvůli ochraně proti přetížení (omezení počtu požadavků),
- zapisuje do přístupových záznamů serveru spolu s požadovanou adresou, kódem odpovědi serveru a časem a počtem požadavků. Záznamy slouží k zajištění bezpečnosti a provozu (např. odhalení útoků) a mažou se každý den o půlnoci, takže se uchovávají **nejvýše 24 hodin**.

Server neukládá polohu ani žádné jiné údaje o vás.

### Upozornění na nové ceny
K doručování upozornění používá aplikace službu **Firebase Cloud Messaging** společnosti Google. Služba přiděluje instalaci aplikace náhodný identifikátor (token), pomocí kterého Google upozornění doručí. Tento identifikátor nezpracováváme my, ale Google podle svých [zásad ochrany soukromí](https://policies.google.com/privacy) a [podmínek služby Firebase](https://firebase.google.com/support/privacy). Upozornění můžete kdykoli vypnout v nastavení telefonu.

### Navigace
Tlačítko „Navigovat“ otevře aplikaci nebo web Google Maps s cílem na vybranou stanici. Od té chvíle se na zpracování údajů vztahují zásady společnosti Google.

## Právní základ
- Poloha a upozornění: váš souhlas udělený v systému Android (čl. 6 odst. 1 písm. a GDPR), který můžete kdykoli odvolat v nastavení telefonu.
- IP adresa v přístupových záznamech a při omezení požadavků: oprávněný zájem na bezpečném a funkčním provozu služby (čl. 6 odst. 1 písm. f GDPR).

## Vaše práva
Máte právo na přístup k údajům, jejich opravu, výmaz, omezení zpracování, vznesení námitky a přenositelnost. Napište nám na **contact@thekrew.app**. Máte také právo podat stížnost u [Úřadu pro ochranu osobních údajů](https://uoou.gov.cz).

## Děti
Aplikace není určena dětem mladším 16 let a vědomě o nich neshromažďuje žádné údaje.

## Změny
Tyto zásady můžeme aktualizovat. Aktuální verze je vždy na této adrese a datum účinnosti je uvedeno nahoře.

---

# Privacy Policy – Ceny paliv pro Tank ONO

*Effective 25 December 2026*

**Ceny paliv pro Tank ONO** (“the app”) is an unofficial app showing fuel prices and stations of the Tank ONO network. It is not an official Tank ONO app and is not affiliated with its operator in any way. See the [Disclaimer](DISCLAIMER.md).

The app is built to process as little data as possible: no sign-up or accounts, no ads, no analytics, and no data is ever sold.

## Who is responsible

Controller: **Martin Kopecký**, contact: **contact@thekrew.app**

## What data is processed

### Device location
If you grant permission, the app reads your device's approximate or precise location to sort stations by distance. **The calculation happens only on your phone – your location is never sent anywhere or stored.** Location is provided by Android via Google Play services, which is covered by [Google's Privacy Policy](https://policies.google.com/privacy). You can revoke the permission at any time in your phone's settings; stations are then sorted alphabetically.

### App settings
Your chosen fuel, currency and station filter are stored only on your phone so the app looks the same next time. Uninstalling the app or clearing its data removes them.

### Communication with the server
The app downloads prices and the station list from ono-api.thekrew.app, hosted by Hetzner Online GmbH in Germany (EU). With every request the server necessarily sees your device's **IP address**, which is:
- briefly kept in the server's memory to protect against overload (rate limiting),
- written to the server's access logs together with the requested URL, the server's response code, and the time and number of requests. The logs are used for security and operations (e.g. spotting attacks) and deleted every day at midnight, so they are kept for **24 hours at most**.

The server does not store your location or any other data about you.

### New price notifications
Notifications are delivered through Google's **Firebase Cloud Messaging**. It assigns the app installation a random identifier (token) that Google uses to deliver notifications. This identifier is processed by Google, not by us, under [Google's Privacy Policy](https://policies.google.com/privacy) and the [Firebase privacy terms](https://firebase.google.com/support/privacy). You can turn notifications off at any time in your phone's settings.

### Navigation
The “Navigovat” button opens the Google Maps app or website with the selected station as the destination. From then on, Google's privacy policy applies.

## Legal basis
- Location and notifications: your consent given through Android (Art. 6(1)(a) GDPR), which you can withdraw at any time in your phone's settings.
- IP address in access logs and rate limiting: legitimate interest in a secure, working service (Art. 6(1)(f) GDPR).

## Your rights
You have the right to access, rectification, erasure, restriction, objection and data portability. Write to **contact@thekrew.app**. You also have the right to lodge a complaint with the Czech data protection authority, [ÚOOÚ](https://uoou.gov.cz).

## Children
The app is not directed at children under 16 and does not knowingly collect data about them.

## Changes
This policy may be updated. The current version is always at this address, with its effective date at the top.

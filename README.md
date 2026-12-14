# Pulsar Social – Pagina de vânzare

Pagina de vânzare cu plată directă pentru Pulsar Social. Conține pachetele START, GROWTH și PULSAR, verificarea comenzii, paginile de stare a plății și formularul de inițiere a colaborării.

## Conținut

| Fișier | Rol |
|---|---|
| `index.html` | Pagina completă, într-un singur fișier. Încarcă React 18.3.1 de pe cdnjs și fonturile Space Grotesk și Inter de pe Google Fonts. |
| `README.md` | Acest fișier. |

Nu necesită instalare sau compilare.

## Publicare

### 1. GitHub
1. Creează un depozit nou pe GitHub, de exemplu `pulsar-social-pagina-vanzare`.
2. Încarcă `index.html` și `README.md` în rădăcina depozitului: „Add file” → „Upload files” → „Commit changes”.

### 2. Vercel
1. În Vercel: „Add New…” → „Project” → importă depozitul de pe GitHub.
2. Framework Preset: **Other**. Build Command și Output Directory rămân goale.
3. Apasă „Deploy”. Fiecare modificare încărcată ulterior pe GitHub se publică automat.

## Adrese utile (pentru e-mailuri și Kit)

Înlocuiește `DOMENIU` cu adresa finală din Vercel:

- Pagina principală: `https://DOMENIU/`
- Servicii: `https://DOMENIU/#servicii`
- Cum lucrăm: `https://DOMENIU/#proces`
- Pachete: `https://DOMENIU/#pachete`
- Întrebări frecvente: `https://DOMENIU/#intrebari`
- Solicitare discuție: `https://DOMENIU/#discutie`

Parametrii UTM se adaugă înainte de `#`, de exemplu: `https://DOMENIU/?utm_source=kit&utm_medium=email&utm_campaign=webinar-email3#pachete`.

Paginile fluxului (previzualizare): `#verificare`, `#plata-confirmata`, `#plata-in-asteptare`, `#plata-esuata`, `#plata-anulata`, `#initiere`.

## Stare actuală: mod de testare

Pagina afișează banda „Mod de testare – nu se efectuează plăți reale.”

Funcționează în browser, fără server:
- navigarea, selectarea pachetelor, verificarea comenzii și schimbarea pachetului;
- validarea formularelor, cu mesaje de eroare specifice;
- evenimentele de conversie trimise în `window.dataLayer` (`page_view`, `view_packages`, `select_package`, `begin_checkout`, `consultation_requested`, `onboarding_started`, `onboarding_completed`).

Nu funcționează încă:
- **Plata.** Butonul „Continuă către plata securizată” validează datele, dar nu creează nicio plată. Este nevoie de Stripe Checkout și de o funcție pe server, de exemplu o funcție Vercel, care validează pachetul și suma și confirmă plata prin webhook.
- **Salvarea datelor.** Formularele de discuție și de inițiere confirmă trimiterea pe ecran, dar datele nu se salvează. Este nevoie de o bază de date (Supabase sau similar).
- **E-mailurile tranzacționale și integrarea Kit.**
- **Paginile de stare a plății.** Sunt previzualizări. În producție trebuie afișate numai pe baza confirmării Stripe.

## Informații de completat înainte de plăți reale

Logoul oficial, datele juridice și de contact, tratamentul TVA, livrabilele exacte ale fiecărui pachet (afișate acum „De confirmat”), modelul de plată și reînnoirea, durata contractuală, condițiile de anulare și rambursare, Termenii și condițiile, Politica de confidențialitate, fotografiile pentru secțiunile Problemă și Soluție, portofoliul real.

## Identitate vizuală

Negru profund `#050505` · Gri închis `#161616` · Verde neon `#B6FF00` · Alb `#F5F5F5` · Titluri Space Grotesk · Text Inter.

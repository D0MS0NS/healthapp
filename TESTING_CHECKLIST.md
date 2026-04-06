# HealthApp Testing Checklist

Tento checklist je pripraveny pro prvni realne testovani s rodinou nebo malou skupinou lidi.

## 1. Pred nasazenim

Projdi lokalni kontrolu:

```bash
npm run lint
npm run build
```

Pokud oboji projde, frontend je pripraveny k nasazeni.

## 2. Supabase migrace

V Supabase SQL editoru nebo pres CLI pust tyto migrace v tomto poradi:

1. `supabase/migrations/20260406_profile_health_metrics.sql`
2. `supabase/migrations/20260406_weight_and_nutrition.sql`
3. `supabase/migrations/20260406_gamification.sql`
4. `supabase/migrations/20260406_entry_dedup_and_xp_caps.sql`
5. `supabase/migrations/20260406_meal_templates_and_notifications.sql`
6. `supabase/migrations/20260407_social_graph_and_leaderboard.sql`

Poznamka:
- v tomto workspace momentalne neni nainstalovany `supabase` CLI
- migrace proto musis spustit v Supabase dashboardu nebo po lokalni instalaci CLI

## 3. Storage buckety

V Supabase Storage vytvor:

1. `avatars`
2. `event-covers`

Pokud buckety nevytvoris:
- appka nespadne
- ale upload avataru a cover image nebude fungovat naplno

## 4. Seed data

Rozhodni, jak chces testovat:

### Varianta A: cista produkcni test data
- `seed.sql` nespoustej
- nechej uzivatele vytvaret si vlastni data

### Varianta B: demo start
- pust `supabase/seed.sql`
- pocitej s tim, ze v appce budou demo eventy a demo registrace

Pro rodinne testovani je obvykle lepsi:
- seed nepoustet v plnem rozsahu
- nebo ho zjednodusit jen na demo eventy bez cizich registraci

## 5. Deploy

Doporuceny setup:

1. push kod na GitHub
2. import projektu do Vercelu
3. do Vercelu nastav:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`

Po deployi zkontroluj:
- landing page
- login
- registraci
- dashboard po prihlaseni

## 6. Smoke test pred pozvanim rodiny

Na jednom cistem uctu projdi:

1. registrace
2. login
3. onboarding
4. profil a nastaveni
5. spanek zapis
6. aktivita zapis
7. zdravi zapis
8. vyziva zapis
9. vaha zapis
10. dashboard
11. kalendar
12. event registrace
13. pratele
14. leaderboard
15. notifikace

## 7. Rodinne testovani

Idealni je:
- 3 az 5 lidi
- 7 az 10 dni

Zadani pro kazdeho testera:

1. vytvorit si ucet
2. doplnit profil
3. zapsat aspon 3 dny spanku
4. zapsat aspon 3 dny aktivity
5. zapsat aspon 3 dny zdravi
6. zapsat aspon 3 dny vyzivy
7. zapsat aspon 1 vahu
8. pridat si pritele
9. podivat se na leaderboard
10. prihlasit se na event

## 8. Co sbirat jako feedback

Neptej se jen "libi / nelibi". Sleduj:

1. kde se ztratili
2. co nepochopili
3. co trvalo moc dlouho
4. co chteli kliknout a nenasli
5. co by pouzivali denne
6. co je nebavilo vyplnovat

## 9. Bug log

Doporuceny format:

- `Bug`
  - co se stalo
  - kde se to stalo
  - jak to zopakovat

- `UX problem`
  - co bylo nejasne
  - co uzivatel cekal jinak

- `Feature request`
  - co chybi
  - proc by to pouzivali

## 10. Co muzu udelat ja hned znovu

V tomhle workspace ti muzu pomoct s:
- dalsim polishingem UI
- opravou bug reportu
- pripravenim seedu pro testery
- release notes
- testovacim scenarem

Ale nemuzu primo za tebe:
- otevrit tvoji Supabase dashboard session
- spustit migrace na vzdalenem projektu bez CLI/pripojeni
- vytvorit buckety v tvojem Supabase uctu
- nasadit projekt do tveho Vercelu bez pristupu k nemu

## 11. Doporuceny dalsi krok

Ted udelej toto:

1. pust vsechny migrace
2. vytvor buckety
3. nasad appku na Vercel
4. vrat se sem s prvnim error logem nebo potvrzenim, ze je hotovo

Pak navazeme dalsim krokem.

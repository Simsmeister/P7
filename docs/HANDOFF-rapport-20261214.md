# Overdragelse: rettelser af rapporten (14-12-2026)

Til Tristan. Frederik løb tør for tokens midt i arbejdet. Her er status, og hvad der mangler.

Filerne med rettelser ligger på det private Drive, ikke her. Repoet er offentligt, og appendikset indeholder interviews og helbredsoplysninger.

- **Fejlliste:** Google Doc'en "Rapport-review 14-12-2026 – samlet fejlliste" i P7-mappen på Drive. Den har cirka 470 fund fra 7 AI-reviewere med fil, linje, problem og forslag.
- **Rettede filer:** `rapport-rettelser-20261214.zip` i P7-mappen på Drive. Den indeholder 19 .tex/.bib-filer i Overleaf-mappestrukturen, i alt cirka 140 rettede linjer.

## Sådan lægges rettelserne ind
1. Hent zippen og pak den ud.
2. Lav en kopi eller et snapshot af Overleaf-projektet først, så ændringerne kan rulles tilbage.
3. Upload hver fil til Overleaf i samme mappe. Overleaf spørger, om den skal overskrive: sig ja.
   **Vigtigt:** Filerne er rettet ud fra Overleaf-kilden fra formiddagen den 14-12-2026. Har nogen rettet i de samme filer siden, overskriver uploaden deres ændringer. Sammenlign i så fald før upload, fx med Overleafs History.
4. Kompilér, og tjek at der ikke er nye fejl.

## Hvad er rettet (efter gruppens beslutninger)
- **Stave-, grammatik- og tegnfejl** i hele rapporten og alle appendikser:
  - løse og lige anførselstegn;
  - "a a";
  - britisk stavning;
  - forkortelser skrives ud første gang (UES-SF, SUS, VGDS);
  - `--` i intervaller.
- **Appendix A:** Expert 1's "Jeg kan godt svare nej til det" ved 00:33:37 har fået en kort note: hun svarer nej til, at paperet skal sendes til hende først.
- **Anonymisering:**
  - "Trine" er erstattet med "Expert 1" overalt (A, B, H).
  - Den tredje fysioterapeuts navn og adresse er erstattet med "[navn]" og "[adresse]" (A).
  - Et navn i F er erstattet med "[name]".
  - "Halvblind" i H er erstattet med "[personlig bemærkning udeladt]".
  - ADHD-noten for P7 i I er fjernet.
- **Appendix I:** P11 har fået en note om, at deltageren er ordblind.
- **Scorer:** P5's score er fjernet fra observatørnoten (57k mod 67.000 i transskriptionen).
- **Pilotdeltagere hedder P01–P04** i C, D, E, F og i pilotafsnittet i Design. Den endelige test bruger stadig P1–P11.
- **Netværkets træningsdata:** Design skriver nu, at netværket blev trænet på 2.205 syntetiske eksempler, hvoraf 1.792 blev brugt til træning og 413 holdt ude.
- **Kalibrering:** teksten siger nu "ni af elleve (alle undtagen P4 og P7)". Temaskemaet viser ti, fordi rækken også dækker tekniske fejl: P7's hånd var drejet. Tæller I P4 med, bliver det ti.
- **Bibliografi:**
  - Den dobbelte nøgle `levin_emergence_2015` er fjernet fra `engagement.bib`.
  - DOI-nummeret, der stod som sidetal i Coers 2026, fjernes nu med en sourcemap i `data/preamble.tex`.

## Tjek disse rettelser
Følgende går lidt ud over ren sprogrettelse:
- Discussion: "players who were mostly without shoulder problems", fordi P4 havde skulderproblemer.
- Discussion: kun Expert 2 leverede øvelserne, ikke begge eksperter.
- Conclusion: "were not recruited for shoulder injuries".
- Appendix I: P11's "blå streg" er nu "blå ring" i observatørnoten.
- Introerne til D og I siger nu, at åbenlyse stavefejl er rettet. Før stod der "reproduced unedited".

## Ikke gjort endnu
1. **Ikke kompileret.** Tjek efter upload.
2. **Tjek mod lydfilerne.** Transskriptionerne er IKKE ændret, så talte ord og ikke-ord fra Whisper står uændret. Agenterne fandt cirka 90 mistænkelige ord, især i F (piloten), A, B og H. Find dem i fejllisten og lyt efter ved tidsstemplerne. Prioritér H 00:03:10 "Det var ondt", fordi det kan handle om smerte.
3. **Navnet `\input{Body/Page0}`:** filen hedder `page0.tex` i zippen. Det virkede i Overleaf, så lad det være.
4. **Bevidst ikke rørt** efter gruppens ønske:
   - titlen;
   - konklusionens påstande;
   - P1's bemærkning om adaptation;
   - etik- og sikkerhedsafsnittet.
5. **Kommentarlinjer (`%`)** i Introduction indeholder stadig eksperternes rigtige navne. Slet dem, før kilden deles.
6. **Indholdsfund fra fejllisten**, ikke rettet, fordi de er indhold:
   - sikkerhedsfunktionerne fra iteration 2 er ikke beskrevet i Design;
   - pausen kan springes over med A;
   - i Methods står "two success criteria", men der defineres tre.

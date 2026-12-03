# Denmark law: court decisions (Domsdatabasen)

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Denmark's case law, which global-law reads at `denmark/national/caselaw/`.

Decisions of the Danish courts (Højesteret, Østre and Vestre Landsret, Sø- og Handelsretten, the district courts and the courts of Greenland and the Faroe Islands) from Domsdatabasen (domsdatabasen.dk), the courts' own open judgment database, with the text as the courts published it (pseudonymised by the courts). One file per case and one commit per case, in decision-date order, dated the day of the decision; a case file holds every decision document on the case (dom, kendelse, retsbog). Protected cases (family, minors, sexual offences, health, foreigners and asylum) are left out. Layout: `<court>/<year>/<case-number>.md`, each with YAML front matter (court, date, number, url, source, ECLI).

Currently: 5,417 cases published, decided 1990-02-22 to 2026-12-03 (60.7% of the 8,920 cases in Domsdatabasen); 2,807 held back as protected.

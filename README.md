# Slovakia law: court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Slovakia's case law, which global-law reads at `slovakia/national/caselaw/`.

Decisions of the Slovak courts as the Ministry of Justice publishes them on its portal (obcan.justice.sk, "Rozhodnutia"; courts must publish their decisions there under § 82a of Act No. 757/2004 Coll. on Courts, anonymised by the courts themselves). Text is the text layer of each published PDF. One file per decision and one commit per decision, dated the day the decision was issued. Higher courts first (Najvyšší súd SR, Najvyšší správny súd SR, the administrative courts and the Špecializovaný trestný súd), then the regional courts. Protected matters (family law, minors, sexual offences, health, asylum and foreigners) are left out. Layout: `<court>/<year>/<case-number>.md`, each with YAML front matter (court, date, number, url, source, ECLI).

Currently: 32,506 decisions published, issued up to 2024-10-31 (0.69% of the 4,731,748 decisions on the portal, all courts); 6,175 held back as protected.

The Ústavný súd (Constitutional Court) is not on the portal; its own decision search sits behind a CAPTCHA and is not included.

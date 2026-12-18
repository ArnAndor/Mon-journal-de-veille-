# Mon journal de veille

## 18/12/2026 — la fin de vie d’une version

- **Source** : [End-Of-Life (EOL)](https://nodejs.org/en/about/eol) — nodejs.org
- **Ce que j'ai appris** : « When a version reaches End-Of-Life, it means that it will no longer receive updates, including security patches » ; risques : des failles qui ne seront jamais corrigées, des outils qui cessent de fonctionner ; conseil : la section Upgrade to the latest LTS Node.js (OpenJS Foundation, s. d.-b). Liste des mises à jour de sécurité : le 04/12/2026, l’annonce la plus récente (publiée le 02/12) prévoyait des mises à jour pour le mercredi 09/12/2026 : la relire le matin même, avec ses versions concernées (OpenJS Foundation, s. d.-a). node --version : la version installée en semaine 2 était la 24.21.0 ; un poste en v20 ou plus ancienne est en fin de vie : réinstaller la LTS depuis la page Download (semaine 2), chez soi, après la séance. Revérifier les trois adresses et le tableau avant la séance.
- **Pourquoi c'est utile pour un développeur web** : 
- **Ce que je vais faire ou vérifier** : 

## 11/12/2026 — Une page en HTTPS qui appelle une API

- **Source** : [Mixed content](https://kevinbdx35.github.io/dwwm-2026-2027/semaines/s10-qualite-seo-rgpd/vendredi-matin.html) — MDN
- **Ce que j'ai appris** : "Mixed content" désigne les pages web chargées de manière sécurisée qui récupèrent des ressources avec HTTP ou un autre protocole non sécurisé. 
- **Pourquoi c'est utile pour un développeur web** : 
- **Ce que je vais faire ou vérifier** : 

## 04/12/2026 — les favoris et les traceurs 

- **Source** : [Cookies et traceurs : que dit la loi ?](https://www.cnil.fr/fr/cookies-et-autres-traceurs/que-dit-la-loi) — cnil.fr
- **Ce que j'ai appris** : les lignes directrices de 2020 (délibération n° 2020-091, point 13) citent explicitement « le “local storage” mis en œuvre au sein du standard HTML 5 » parmi les technologies visées par l’article 82 : le localStorage est bien un traceur au sens de la CNIL (CNIL, s. d.-b). Dispense : l’article 5 exempte les opérations « strictement nécessaires à la fourniture d’un service de communication en ligne à la demande expresse des utilisateurs » (point 46), et cite « notamment » les traceurs de personnalisation de l’interface « lorsqu’une telle personnalisation constitue un élément intrinsèque et attendu du service » (point 49). Les favoris ne sont pas cités nommément : les rattacher à ces exemptions (enregistrés à la demande de l’utilisateur, pour lui seul, sans autre finalité) reste une interprétation, à présenter comme telle. La recommandation du même jour (délibération n° 2020-092, point 49) conseille d’informer quand même les utilisateurs de ces traceurs exemptés, par exemple dans la politique de confidentialité (CNIL, s. d.-c) : lien direct avec les mentions légales de la semaine 10. Veille reprise de l’ancienne semaine 9 ; adresses des quatre sources contrôlées le 19/11/2026 (elles répondent), phrase de l’OWASP relue le même jour. Les deux délibérations de la CNIL (PDF) ont été relues le 19/11/2026 : délibération n° 2020-091, point 13 (le « local storage » cité mot pour mot), article 5 (titré « Articles 5 – Sur les traceurs exemptés de consentement » dans le PDF), point 46 (citation exacte) et point 49 (citation exacte, la liste est introduite par « notamment ») ; délibération n° 2020-092, point 49 (l’article 82 n’impose pas d’informer, mais la Commission le recommande, par exemple dans la politique de confidentialité). Chaque point cité est conforme : rien n’a été retiré..
- **Pourquoi c'est utile pour un développeur web** : 
- **Ce que je vais faire ou vérifier** : 

## 30/11/2026 — Titre court du sujet

- **Source** : [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — cheatsheetseries.owasp.org
- **Ce que j'ai appris** : afficher toute donnée avec textContent (« safe sinks ») ; ne jamais mettre une donnée extérieure dans innerHTML ; valider les saisies.
- **Pourquoi c'est utile pour un développeur web** :  
- **Ce que je vais faire ou vérifier** : 

## 20/11/2026 — 

- **Source** : [github.com](https://github.com/tc39/notes/blob/HEAD/meetings/2023-01/jan-30.md#change-array-by-copy) — github 
- **Ce que j'ai appris** : le TC39 est le comité technique d’Ecma International qui fait évoluer ECMAScript ; une proposition passe par des étapes (stages) de 0 à 4 ; au stage 4, elle est terminée et entre dans la norme de l’année. toSorted vient de Change Array by Copy, année de publication prévue 2023 (liste vérifiée le 10/11/2026), avec toReversed, toSpliced et with.
- **Pourquoi c'est utile pour un développeur web** : .
- **Ce que je vais faire ou vérifier** : .

## 13/11/2026 — Baseline

- **Source** : [Baseline (compatibility)](https://developer.mozilla.org/fr/docs/Glossary/Baseline/Compatibility) — MDN 
- **Ce que j'ai appris** : Baseline prend en compte la prise en charge dans sértin navigateurs. c'est un résumé de la compatibilité des navigateurs
- **Pourquoi c'est utile pour un développeur web** : permait de savoir se qui est utilisable ou non.
- **Ce que je vais faire ou vérifier** : .


## 30/10/2026 — les mots de passe

- **Source** : [Recommandations relatives à l’authentification multifacteur et aux mots de passe](https://messervices.cyber.gouv.fr/guides/recommandations-relatives-lauthentification-multifacteur-et-aux-mots-de-passe) — messervices 
- **Ce que j'ai appris** : tous les site ne font pas face au même menace et n'on donc pas besoin du même niveau de securiter.
- **Pourquoi c'est utile pour un développeur web** :il faut savoir mener des analise de securiter.
- **Ce que je vais faire ou vérifier** : verifier mes contes.
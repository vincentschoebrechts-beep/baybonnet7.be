# baybonnet7.be

Page d'accueil de la résidence Henri Vieuxtemps – ACP Parc du Bay-Bonnet, Pavillon 7 (Fléron).
Publiée avec GitHub Pages sur https://baybonnet7.be. Les documents protégés restent sur https://greenserver.be/files/.

Polices : Cormorant Garamond et Barlow, sous licence SIL Open Font License (voir `fonts/`).

## Avis aux occupants

Les avis courts en haut de la page viennent de `avis.json`. Chaque avis :

- `titre` : la date et l'essentiel, en gras ;
- `texte` : une phrase de complément (facultatif) ;
- `contact` : `nom` et `telephone` (facultatif, le numéro devient un lien d'appel) ;
- `source` : d'où vient l'avis (affiché au survol) ;
- `afficherDu` / `afficherJusquau` : dates `AAAA-MM-JJ`, incluses. L'avis disparaît tout seul le lendemain de `afficherJusquau`.

Pour un avis à plusieurs dates, mettre une entrée par période (par exemple « mardi 8 et mardi 29 » jusqu'au 8, puis « mardi 29 » du 9 au 29).

# The Circle — site vitrine

Site de [thecircletickets.com](https://thecircletickets.com), hébergé sur Netlify (déploiement automatique à chaque commit sur `main`).

- `index.html` : la page (DA The Circle, pastels uniquement).
- `events.json` : les évènements affichés. Un objet par évènement ; un évènement disparaît du site le lendemain de sa `date_fin`.

```json
{"evenement":"Angèle","sous_titre":"INSTINCT TOUR","categorie":"Concert","statut":"Places dispo","lieu":"PARIS — ACCOR ARENA","dates":"8, 9 & 10 mars 2027","date_fin":"2027-03-10","couleur":"#D2C7EE"}
```

`categorie` : Concert, Sport ou Festival. `statut` : Précommande, Places dispo, Bientôt ou Complet (masqué). `couleur` : #D2C7EE, #CBDDB8, #F4C7A7, #BCD6EC, #F0C3D1 ou #F1E1A6.

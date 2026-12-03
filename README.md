# Coordinateur automatique

Outil à projeter en classe (Terminale STMG, management) pour faire vivre le mode de coordination **automatisation des procédures**.

Une « machine » appelle les élèves un à un pour qu'ils se rangent en file, puis leur donne des ordres (gestes, échanges de places) de plus en plus vite, jusqu'à une phase de surcharge. Aucun humain ne donne d'ordre : c'est le système qui impose l'ordre et le rythme.

## Utilisation

1. Ouvrir la page (GitHub Pages) sur le PC relié au vidéoprojecteur.
2. Sélectionner les élèves volontaires (ou 10 / 15 au hasard).
3. Régler la cadence, le nombre de gestes et d'échanges, puis **Lancer la procédure**.
4. Pendant l'appel : `Espace` = pause, `Échap` = arrêt.

## Déroulé

- **Phase 1** : mise en file, un élève à la fois.
- **Phase 2** : gestes à exécuter, avec accélération progressive.
- **Phase 3** : échanges de places.
- **Phase 4** : surcharge, mélange rapide de gestes et d'échanges jusqu'à ce que chaque élève ait été sollicité.
- **Final** : la machine accélère encore, la voix se dérègle, les alertes de surchauffe s'accumulent… jusqu'au plantage.

Pour adapter la liste à une autre classe, modifier le tableau `CLASS` dans `index.html`.

Fichier HTML unique, sans installation. Voix de synthèse et sons gérés par le navigateur.

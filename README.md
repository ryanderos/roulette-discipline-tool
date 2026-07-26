# 🎯 Outil de Discipline — Roulette

Outil **éducatif** de gestion de bankroll et de discipline pour la roulette.
Application web autonome : un seul fichier `index.html`, HTML/CSS/JS vanilla,
**aucune dépendance**, aucun build. Fonctionne directement dans le navigateur.

## ⚠️ Avertissement important

- La roulette est un jeu à **espérance mathématique négative** : sur la durée, le casino gagne toujours.
- Chaque tirage est **indépendant** des précédents. Aucun numéro n'est jamais « dû » (sophisme du joueur / *gambler's fallacy*).
- Cet outil **ne prédit rien** et **ne procure aucun avantage**. Aucune stratégie de mise (mise fixe, D'Alembert, Martingale) ne modifie l'espérance négative du jeu.
- Son seul but : aider à **fixer et tenir une discipline** (budget, stop-loss, stop-win) pour viser de petits gains sécurisés et limiter les pertes.
- Aucune connexion à un casino, aucun scraping : **saisie 100 % manuelle**.

En cas de difficulté liée au jeu (France) : **09 74 75 13 13** — Joueurs Info Service (appel non surtaxé).

## Fonctionnalités

- Configuration de session : budget 20–50 € (défaut 20 €), mise unitaire, gain visé/tour, stop-loss (−30 %), stop-win (+20 %).
- Moteur de mise : **mise fixe** par défaut, **D'Alembert doux** en option, **Martingale désactivée par défaut** avec avertissement fort si activée.
- Statistiques optionnelles « chaud/froid » — **descriptives uniquement, sans valeur prédictive**.
- Historique court des derniers numéros (gestion des doublons).
- Journal de session + graphique d'évolution de la bankroll (Canvas natif).
- Arrêt automatique **bloquant** au stop-loss / stop-win (déblocage via « Nouvelle session »).
- Export / import JSON, persistance automatique (localStorage).

Tous les champs de statistiques sont **optionnels** : l'outil fonctionne parfaitement en mode « bankroll pure », sans aucune donnée.

## Utilisation

Ouvrez simplement le site (ou `index.html` en local). Tout tourne côté navigateur, aucune donnée n'est envoyée.

## 🌐 Site en ligne

👉 **https://ryanmonedero7.github.io/roulette-discipline-tool/** _(hébergé sur GitHub Pages)_

## Licence

Usage éducatif. Jouez avec modération.

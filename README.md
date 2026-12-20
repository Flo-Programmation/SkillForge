# SkillForge

Tableau de bord gratuit pour pratiquer un peu chaque jour sur tes plateformes d'apprentissage (cybersécurité, développement, SQL, algorithmique) et suivre tes progrès.

![Aperçu de SkillForge](docs/apercu.png)

![Statistiques](docs/statistiques.png)

**Essayer en ligne :** https://flo-programmation.github.io/SkillForge/

## Télécharger et utiliser

1. Va dans [Releases](https://github.com/Flo-Programmation/SkillForge/releases/latest) et télécharge `SkillForge.zip` (ou directement `index.html`).
2. Décompresse le dossier.
3. Ouvre `index.html` dans ton navigateur (Chrome, Firefox, Edge, Safari).

Pas d'installation, pas de compte, pas de connexion obligatoire. Un seul fichier HTML.

## Fonctions

- 12 plateformes prêtes à l'emploi (TryHackMe, Root-Me, LeetCode, HackerRank, SQLBolt…), un catalogue et l'ajout de tes propres sites
- Affichage minimaliste : favoris en haut, liste compacte avec recherche et menu d'actions
- Série de jours, calendrier, jours de repos (flocon) qui ne cassent pas la série
- Chrono de session, mode concentration, notes par session
- Statistiques, carte d'activité sur 26 semaines, bilan hebdomadaire
- Défi de la semaine, suggestions du jour
- Mémos rangés en dossiers, éditeur de texte (titres, gras, couleurs, surlignage, listes, citations, blocs de code, liens), enregistrement automatique
- Révision espacée des fiches « À retenir » (1, 3, 7, 21 jours) et date de rappel au choix
- Rappel quotidien de pratique avec notification du navigateur
- Veille générale mise à jour toute seule (Franceinfo, Next, Numerama, Le Monde Informatique, Korben, CERT-FR, ZATAZ, Journal du hacker, Hacker News), avec un badge discret pour les nouveautés
- Paramètres rangés par onglets
- Sauvegarde en fichier `.json` pour changer d'appareil
- Responsive (ordinateur, tablette, téléphone), raccourcis clavier

## Tes données

Tout est enregistré dans le stockage local de ton navigateur (`localStorage`). Ta progression n'est envoyée nulle part : pas de compte, pas de cookie, pas de traceur, pas de mesure d'audience, police d'écriture intégrée au fichier.

La veille charge des actualités via [rss2json.com](https://rss2json.com) et l'API de Hacker News, qui voient ton adresse IP. Tu peux la couper dans **Paramètres > Veille**.

Si tu vides les données de ton navigateur, ta progression disparaît. Pense à faire **Paramètres > Mes données > Télécharger** de temps en temps.

## Mentions légales et confidentialité

Accessibles depuis le pied de page de l'application (liens « Mentions légales », « Confidentialité », « Crédits »).

## Crédits

- Police [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (Tokotype), SIL Open Font License 1.1
- Icônes [Lucide](https://lucide.dev), licence ISC
- Logos de plateformes [Simple Icons](https://simpleicons.org), CC0 1.0. Les marques appartiennent à leurs propriétaires. SkillForge n'est affilié à aucune de ces plateformes.

## Contribuer

Une idée, un bug ? Ouvre un [ticket](https://github.com/Flo-Programmation/SkillForge/issues).

## Licence

[MIT](LICENSE) © 2026 Flo-Programmation

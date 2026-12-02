# GRIND Store

**La plateforme officielle de distribution des applications et contenus G-SOCIETY.**

GRIND Store est pensé comme une boutique Android légère, installable et adaptée aux connexions limitées. Elle commencera comme une PWA (application web installable), puis pourra être emballée en application Android lorsque le parcours de téléchargement et de mise à jour sera stable.

## Objectifs

- Présenter GRIND et les futures applications G-SOCIETY.
- Afficher automatiquement les nouvelles versions APK de GRIND depuis ses GitHub Releases.
- Conserver l'historique des versions, les notes de version, la taille et l'empreinte SHA-256.
- Proposer progressivement un catalogue d'accessoires numériques pour les avatars GRIND.
- Fournir une console d'administration pour le catalogue, la modération et le support, sans validation manuelle des publications APK officielles.

## Principe central

Les releases du dépôt `souleyabdoul789-cyber/grind-frontend` sont la source officielle des APK GRIND. Une publication issue d'un build réussi est découverte et enregistrée automatiquement par le Store. L'administration ne publie pas ces APK à la main.

Les APK restent hébergés sur GitHub Releases. GRIND Store conserve les métadonnées et les liens, pas une seconde copie des fichiers.

## Architecture

Voir [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) pour les composants, les flux automatiques, le modèle de données, la sécurité, l'administration et le plan de réalisation.

## Dépôt de travail

Nom de produit : **GRIND Store**  
Nom GitHub souhaité : **grind-store**  
Base de départ : ancien dépôt vide `glitch` (à renommer dans les paramètres GitHub).

## État

- [x] Dépôt vide sélectionné.
- [x] Architecture initiale documentée.
- [ ] Renommer le dépôt GitHub en `grind-store`.
- [ ] Construire le squelette PWA.
- [ ] Construire l'API et la synchronisation automatique des releases.
- [ ] Ajouter la console d'administration.
- [ ] Intégrer progressivement les accessoires d'avatar existants dans GRIND.

Aucune donnée réelle d'utilisateur, aucun secret et aucun paiement ne sont nécessaires pour cette première étape.

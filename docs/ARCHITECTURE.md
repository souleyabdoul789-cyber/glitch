# Architecture initiale — GRIND Store

## 1. Produit

GRIND Store est un catalogue officiel d'applications et de contenus G-SOCIETY. Il doit rester léger, rapide sur Android d'entrée de gamme et utilisable avec une connexion mobile limitée.

Le produit commence en **PWA installable**. Une application Android Capacitor pourra ensuite être ajoutée si la détection de la version installée et le parcours de mise à jour nécessitent l'accès aux API Android.

### Navigation proposée

1. **Accueil** — application mise en avant, nouveautés et raccourcis.
2. **Applications** — GRIND aujourd'hui, autres applications G-SOCIETY ensuite.
3. **Mises à jour** — dernière version, historique, notes et téléchargement.
4. **Avatars** — accessoires numériques, catégories et objets possédés.
5. **Compte** — profil GRIND, téléchargements et éléments débloqués.

Les cartes d'application doivent afficher : icône, nom, éditeur vérifié, courte description, version, taille, statut (à jour / mise à jour disponible), date de publication et action principale. La fiche détaillée ajoute les captures d'écran, les nouveautés, les permissions Android, l'empreinte du fichier et l'historique des versions.

Ne pas afficher de fausses notes, de faux avis ou de compteurs de téléchargements inventés.

## 2. Architecture technique

Monorepo prévu :

```text
grind-store/
├── frontend/                 # React + Vite, PWA
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── features/
│   │   │   ├── applications/
│   │   │   ├── updates/
│   │   │   ├── avatars/
│   │   │   └── account/
│   │   └── services/
│   └── public/
├── backend/                  # FastAPI
│   ├── app/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── releases/
│   │   ├── catalog/
│   │   ├── inventory/
│   │   ├── admin/
│   │   └── models/
│   └── tests/
├── docs/
└── README.md
```

- Frontend : React + Vite, cohérent avec le frontend actuel de GRIND.
- API : FastAPI + SQLAlchemy.
- Base Store : tables propres au Store, séparées des tables métier de GRIND.
- Hébergement envisagé : frontend en site statique et API en service Render.
- Les APK restent dans GitHub Releases. Les images du catalogue sont servies par une solution média dédiée lorsqu'elle sera nécessaire.

Ne pas recopier les mots de passe ni les sessions GRIND dans la base Store.

## 3. Publication automatique des APK GRIND

### Source de vérité existante

Le dépôt `souleyabdoul789-cyber/grind-frontend` possède déjà deux workflows :

- `.github/workflows/android-apk.yml` : build l'APK après un push sur `main`, si le build est déclenché normalement.
- `.github/workflows/publish-android-release.yml` : après un build réussi, publie une GitHub Release et ses assets : `GRIND.apk`, `grind-update.json` et le relevé SHA-1 Android. Le manifeste contient notamment le package `com.gsociety.grind`, le numéro de version, le versionCode, l'URL de téléchargement, la taille et le SHA-256.

Le Store doit consommer ce mécanisme existant au lieu de lancer une seconde compilation ou de demander à un admin de téléverser l'APK.

### Flux automatique cible

1. Un commit est poussé sur `main` dans le frontend GRIND.
2. GitHub Actions compile l'APK.
3. Si le build réussit, le workflow existant publie la release et son manifeste.
4. Le backend Store détecte la release via un webhook GitHub signé. Une synchronisation planifiée sert de secours.
5. Il vérifie le dépôt source autorisé, le tag, le package Android, la version, le versionCode, la présence de `GRIND.apk`, sa taille, le SHA-256 et l'identité du certificat de signature attendue.
6. Si toutes les vérifications passent, la version est ajoutée à l'historique et devient disponible automatiquement. Sinon, elle est mise en quarantaine et n'est pas proposée au téléchargement.
7. L'accueil et la page GRIND affichent la nouvelle version.

Aucune action de publication manuelle n'est nécessaire pour les releases officielles valides. L'admin peut toutefois suspendre une version ou revenir à la dernière version fiable en cas d'incident.

### Notes de version

Le Store doit afficher les nouveautés fonctionnelles, pas uniquement les détails du build. Il faudra améliorer la génération des notes de release GRIND pour qu'elles décrivent réellement les fonctionnalités du commit publié. Le Store ne doit pas inventer de nouveautés à partir d'un numéro de version.

### Limite Android à respecter

Un site web ou une PWA ne peut pas installer silencieusement une APK sur Android. Le téléchargement et l'installation passent par le mécanisme système et nécessitent une confirmation de l'utilisateur. Une future version native pourra mieux détecter la version GRIND installée, mais ne doit pas contourner la confirmation Android.

## 4. Authentification et administration

L'utilisateur se connecte avec son compte GRIND. Le backend Store vérifie le jeton auprès de l'API GRIND ; il ne reçoit jamais le mot de passe du compte.

L'administration possède ses propres autorisations côté serveur :

- `super_admin` : configuration et attribution des rôles.
- `catalog_admin` : gestion des fiches d'applications et des accessoires.
- `moderator` : traitement des signalements et contenus problématiques.

Le premier compte administrateur est défini de manière contrôlée côté serveur. Le frontend ne décide jamais qu'un utilisateur est admin. Toutes les opérations d'administration sont journalisées.

L'admin gère les fiches, images, catégories, signalements et contenus du Store. Il ne publie pas les APK GRIND officielles : leur publication reste liée au workflow automatique.

## 5. Catalogue et accessoires d'avatar

Le backend GRIND possède déjà :

- `avatar_catalogue.py` : catalogue d'objets avec identifiants stables, catégories, gratuité et champs `prix_g`.
- `GET /api/avatar/catalogue` : lecture du catalogue.
- `AvatarDeblocage` : enregistrement des objets débloqués.
- Une vérification serveur qui empêche de sélectionner un objet verrouillé.

En revanche, le code consulté ne montre pas encore de véritable parcours d'achat : les prix du catalogue ne suffisent pas à effectuer une transaction. Le Store ne doit donc pas prétendre vendre les objets avant que l'opération de paiement/déblocage soit implémentée côté serveur.

Règle d'intégration : le Store référence les identifiants d'objets GRIND existants et demande au backend GRIND de confirmer un déblocage. Il ne modifie jamais directement la base GRIND et ne fait pas confiance à un prix envoyé par le navigateur.

Première étape recommandée : afficher les accessoires, leurs aperçus, les catégories et leur statut (gratuit / verrouillé / possédé). Le mécanisme de paiement ou de crédits sera conçu séparément, avec prix transparents, confirmation explicite et historique des transactions. Pas de coffres aléatoires ni d'achats donnant un avantage scolaire.

## 6. Modèle de données Store

Tables prévues :

- `store_apps` : fiche d'une application (nom, identifiant, éditeur, description, icône, statut).
- `store_app_versions` : version, versionCode, tag, date, taille, SHA-256, URL de téléchargement, notes et état de validation.
- `store_categories` : catégories d'applications et de contenus.
- `store_items` : fiches d'accessoires numériques, liées à un identifiant d'objet GRIND.
- `store_admins` : utilisateurs autorisés et rôles.
- `store_reports` : signalements.
- `store_audit_logs` : actions administratives et synchronisations.

Les transactions, soldes et inventaires ne seront ajoutés que lorsque les règles d'achat seront arrêtées. Ils doivent être traités côté serveur avec des transactions atomiques pour éviter les doubles débits ou les objets attribués plusieurs fois.

## 7. Sécurité et fiabilité

- Accepter les releases APK uniquement du dépôt officiel configuré.
- Vérifier la signature du webhook GitHub et ne jamais placer son secret dans le frontend.
- Vérifier le SHA-256 téléchargé et l'identité du certificat Android attendue.
- Ne jamais remplacer l'historique par la seule dernière version.
- Quarantainer toute version invalide ; garder une option de suspension et de retour arrière.
- Ne jamais exposer de jeton GitHub ou de clé d'administration au navigateur.
- Protéger les routes admin par authentification et autorisation serveur.
- Limiter les téléchargements abusifs et journaliser les actions sensibles.
- Ne pas conserver de données personnelles inutiles.

## 8. Étapes de réalisation

### Phase 1 — Vitrine et releases
- PWA responsive installable.
- Accueil, liste des applications, fiche GRIND et historique.
- Synchronisation automatique des GitHub Releases.
- Détail de version, taille, notes et téléchargement GitHub.
- Design sobre, lisible et léger.

### Phase 2 — Authentification et administration
- Connexion par compte GRIND.
- Console admin avec rôles.
- Gestion des fiches, catégories, images, signalements.
- Historique d'audit.

### Phase 3 — Avatars
- Lecture du catalogue GRIND existant.
- Aperçus et fiches d'accessoires.
- Inventaire des objets possédés.
- Déblocage sécurisé côté backend après définition du mécanisme de paiement ou de crédits.

### Phase 4 — Application Android Store
- Wrapper Capacitor si la PWA ne suffit plus.
- Détection de la version GRIND installée.
- Parcours de mise à jour avec confirmation Android.
- Notifications de nouvelles versions, sur consentement de l'utilisateur.

## 9. Décisions à conserver

- Les APK officielles GRIND sont publiées automatiquement par CI/CD.
- GitHub Releases reste l'hébergement des APK.
- Le Store ne duplique pas le système de mise à jour existant de GRIND ; il le complète.
- Le Store possède une console d'administration, mais celle-ci ne valide pas les publications APK normales.
- Le catalogue d'avatars existant est réutilisé, sans réécrire le système d'avatar.
- Pas de paiements réels dans la première version.

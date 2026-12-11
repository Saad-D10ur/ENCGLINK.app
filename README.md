# ENCGLINK

L'application du campus pour les étudiants d'ENCG, en anglais et en français.

- **Accueil** : une page d’actualités. Les quatre espaces en haut, puis les derniers événements, livres, objets perdus et ressources, présentés sous forme de fiches à faire défiler horizontalement (flèches sur un ordinateur), avec une fiche « Voir plus » à la fin.
- **CampusLink** : événements et clubs. Cliquez sur un événement pour ouvrir sa page et tout savoir à son sujet.
  - **Les photos sur CampusLink** (photos d'événements et de clubs) sont automatiquement recadrées au format portrait 4:5 à partir du centre lors du téléchargement.
  Les **événements** peuvent comporter jusqu'à 8 photos. L'organisateur peut les modifier, ajouter ou supprimer des photos, consulter la liste des participants, ajouter ou supprimer des participants, exclure des personnes et ajouter des invités VIP (un étudiant ou une personne extérieure avec un titre comme « PDG, Groupe Atlas »). Les invités VIP sont visibles par tous sur la page de l'événement. La liste des participants est uniquement visible par l'organisateur. **Seul le créateur de l'événement peut le supprimer** (les administrateurs peuvent toujours le modifier et le modérer).
  Les **clubs** possèdent une photo, une description et une liste de membres visibles par tous les élèves. Le fondateur peut modifier le club, changer sa photo, ajouter, supprimer et exclure des membres, et attribuer des rôles aux membres (président, vice-président, trésorier, secrétaire, responsable de la communication, organisateur d'événements).
  - Un événement ne peut être organisé « par un club » que si vous êtes membre de ce club.
- **Photos de profil** : chaque étudiant peut ajouter une photo (recadrée en carré) sur son profil. Celle-ci apparaît dans la barre supérieure, dans les listes des membres et des participants, ainsi que sur les badges.
**Badges** : sur chaque page de club et d’événement, un membre (ou participant) peut télécharger son badge au format PNG : image, nom, rôle, nom du club ou de l’événement et code QR. Le fondateur et les administrateurs du club (ou l’organisateur et les administrateurs des événements) peuvent également télécharger tous les badges simultanément dans un seul fichier .zip. Le code QR contient du texte clair (club ou événement, nom, rôle, identifiant), ce qui permet à n’importe quel appareil photo de téléphone de le lire, même hors ligne.
- **Messages** : le bouton de conversation en forme de bulle de dialogue en haut (ou dans le menu latéral sur ordinateur) ouvre vos discussions. Écrivez à un étudiant en recherchant son nom ou appuyez sur **Message** à côté d'un membre du club. Chaque étudiant peut rendre son profil **privé** (écran de profil) : les messages des personnes avec lesquelles il n'a jamais échangé auparavant apparaissent alors comme des **demandes de message**. L'expéditeur peut envoyer un seul message, que l'étudiant accepte ou refuse. Après acceptation, les deux peuvent discuter librement. Un expéditeur dont la demande a été refusée ne peut plus écrire. Les profils publics peuvent être contactés directement. Un chiffre rouge sur le bouton indique les messages non lus et les demandes en attente.
- **Discussions de groupe du club** : le fondateur du club peut créer jusqu’à 5 discussions de groupe sur la page du club (par exemple « Organisateurs »). Tous les membres du club peuvent y lire et y écrire. Les membres qui quittent le club perdent l’accès à ces discussions.
- **ReBook** : vendre, échanger ou donner des livres, avec photos et recherche
- **LostLink** : signaler les objets perdus ou trouvés, les marquer comme résolus
- **StudyLink** : partagez et téléchargez des cours, des résumés, des exercices et des examens
- **Mode clair et mode sombre** : le bouton soleil/lune en haut. Tant que l’utilisateur n’appuie pas dessus, l’application suit les paramètres de son téléphone ou de son ordinateur. Ensuite, elle mémorise son choix sur cet appareil.

Tout se déroule sur votre ordinateur. Vos comptes, mots de passe, photos et fichiers sont stockés dans le dossier « data » à côté de l’application. C’est gratuit et aucune connexion internet n’est requise après l’installation.

---

## 1. Lancez-le sur votre ordinateur

Vous avez besoin de **Node.js 22.13 ou une version plus récente** (gratuit). Pour vérifier votre version, ouvrez un terminal et saisissez `node --version`. Si Node.js est absent ou antérieur, téléchargez la version **LTS** depuis https://nodejs.org et installez-la avec les options par défaut.

- **Windows :** double-cliquez sur `START-WINDOWS.bat`
- **Mac ou Linux :** ouvrez un terminal dans ce dossier et exécutez `sh start-mac-linux.sh`

Une fenêtre affiche quelque chose comme :

```
Sur cet ordinateur : http://localhost:3000
Sur votre téléphone : http://192.168.1.23:3000 (même réseau Wi-Fi)
```

Ouvrez la première adresse dans votre navigateur, appuyez sur **Créer un compte**, et vous êtes connecté. **Le premier compte créé devient l'administrateur** (il peut supprimer n'importe quel message), alors créez le vôtre en premier.

Laissez la fenêtre ouverte pendant que les utilisateurs utilisent l'application. Fermez-la pour arrêter l'application.

## 2. Utilisez-le sur votre iPhone

1. Connectez le téléphone au **même réseau Wi-Fi** que l'ordinateur.
2. Ouvrez **Safari** et saisissez l'adresse « Sur votre téléphone » depuis la fenêtre.
3. Appuyez sur le bouton **Partager**, puis sur **Ajouter à l'écran d'accueil**.

ENCGLINK possède désormais sa propre icône et s'ouvre en plein écran comme une application. Tout autre téléphone ou ordinateur connecté au même réseau Wi-Fi peut faire de même, y compris le téléchargement sur un autre téléphone.

Si la page ne s'ouvre pas sur votre téléphone, cela est généralement dû au pare-feu de votre ordinateur. Autorisez Node.js sur les réseaux privés lorsque Windows vous le demande. Certains réseaux Wi-Fi scolaires ou publics bloquent également la communication entre les appareils. Le partage de connexion de votre téléphone permet de contourner ce problème.

## 3. Partagez-le en dehors de votre réseau Wi-Fi

L'application fonctionne parfaitement via une simple adresse `http://`, mais deux petites limitations subsistent : elle ne peut pas être utilisée hors ligne et le bouton « Copier » des coordonnées permet uniquement de sélectionner le texte. Ces deux limitations disparaissent automatiquement si l'application est accessible via `https://`.

Pour permettre aux gens d'y accéder de n'importe où, vous disposez de deux itinéraires gratuits :

- **Lien de démonstration rapide :** un outil de tunnel gratuit tel que Cloudflare Tunnel ou ngrok donne à votre application en cours d'exécution une adresse `https://` temporaire.
- **Hébergement permanent :** téléchargez votre projet sur un hébergeur gratuit compatible avec Node.js. Assurez-vous que l’hébergeur conserve les fichiers entre les redémarrages, sinon le dossier `data` (vos comptes et vos fichiers téléchargés) sera réinitialisé.

**Vous voulez qu'il soit accessible à tous, gratuitement ?** Lisez `DEPLOY.md` : un lien public en un clic depuis votre propre ordinateur (`START-PUBLIC-WINDOWS.bat` ou `start-public.sh`), ou un serveur gratuit toujours actif.

## 4. Paramètres (`config.json`)

| Paramètres | Fonctionnement |
| --- | --- |
| `port` | Le numéro de port. Modifiez-le si 3000 est déjà utilisé. |
| `allowedEmailDomains` | Seuls ces domaines de messagerie peuvent s'inscrire. Exemple : `["encg-settat.ma"]`. Laissez `[]` pour accepter tout type d'e-mail. |
| `registrationCode` | Si vous définissez un mot ici, les nouveaux étudiants devront le saisir pour s'inscrire. Laissez `""` pour une inscription libre. |
| `maxUploadMB` | Taille maximale du fichier qu'un étudiant peut télécharger (StudyLink). |
| `sessionDays` | Durée de connexion d'un utilisateur. |

Redémarrez l'application après avoir modifié un paramètre.

## 5. Mise à jour depuis une version antérieure

Copiez les nouveaux fichiers par-dessus les anciens, mais **conservez votre dossier `data`**. L'application met à jour la base de données automatiquement lors de son premier lancement ; vos comptes, publications et fichiers existants sont donc conservés.

## 6. Sauvegardez ou déplacez vos données

Tout se trouve dans le dossier **`data`** (`encglink.db` et le dossier `uploads`). Copiez ce dossier pour en faire une sauvegarde. Pour transférer l'application sur un autre ordinateur, copiez l'intégralité du dossier du projet, y compris `data`, et exécutez-la depuis cet ordinateur.

Pour repartir à zéro, arrêtez l'application et supprimez le dossier `data`.

## 7. Comment il est construit (pour votre rapport)

- **Interface utilisateur :** code HTML, CSS et JavaScript pur dans `public/`. Aucun framework. Il s'agit d'une PWA : les fichiers `manifest.webmanifest` et `sw.js` permettent son installation.
- **Serveur :** un seul fichier, `server.js`, utilisant uniquement les fonctionnalités fournies avec Node.js. Aucune installation n'est requise.
- **Base de données :** SQLite (la fonction intégrée de Node `node:sqlite`), un seul fichier à l'emplacement `data/encglink.db`.
- **Mots de passe :** hachés avec scrypt et un sel aléatoire, jamais stockés en texte brut. Les sessions utilisent un jeton aléatoire dans un cookie HttpOnly.
- **Sécurité :** les fichiers téléchargés sont vérifiés par type et contenu, les caractères de recherche sont échappés, les pages sont construites sans injection de code HTML brut et les requêtes modifiant les données doivent provenir de l'application elle-même.
- **Langues :** tous les textes se trouvent dans `public/js/i18n.js`. Ajoutez ou corrigez une phrase à cet endroit.

```
server.js serveur, base de données, comptes, téléchargements
Paramètres config.json
public/
  index.html la page unique
  css/style.css tout le style
  Navigation et écrans js/main.js
  js/i18n.js Textes en anglais et en français
  js/pages/ un fichier par écran (campus, rebook, lost, study, home, profile, auth)
  Le fichier js/theme-init.js applique le choix clair/sombre enregistré avant l'affichage de la page.
  manifest.webmanifest, sw.js, icons/ rendre l'installation possible
Données créées lors de la première exécution : base de données et fichiers téléchargés
```

## Pas encore inclus

- **Un programme d'installation Windows `.exe`.** L'application s'exécute sous Windows via `START-WINDOWS.bat`. Un fichier `.exe` peut être ajouté ultérieurement à l'aide d'un outil tel qu'Electron.
- **Réinitialisation du mot de passe par e-mail.** Un administrateur ne peut pas encore réinitialiser un mot de passe oublié ; un étudiant aurait besoin d’un nouveau compte, ou vous pouvez supprimer sa ligne dans la base de données.
- **Messages privés** entre étudiants. Les contacts sont affichés sous la forme d'un numéro de téléphone ou d'une adresse électronique choisis par l'auteur du message, visibles uniquement par les étudiants connectés.

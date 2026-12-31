# 🇩🇿 DZ IA Studio · Édition Enseignants

**Pensé par Abba Tou. Destiné aux enseignants de FLE.**

Je mets gratuitement DZ IA Studio à la disposition de mes collègues enseignants algériens, avec un objectif pédagogique et sans démarche commerciale.

### [Télécharger la dernière version de DZ IA Studio (Linux)](https://github.com/ABBAS0181/dz-ia-studio/releases/latest)

**Version recommandée : 9.10.10.2 — Public ou Enseignants.** DZ Adaptive Engine V1 est le moteur local principal : inspection GGUF, sélection des composants compatibles, gestion du chargement et du changement de modèle, protections et diagnostic clair. Toutes les améliorations communes sont conservées. Voir les notes de version et les SHA-256 de la même publication.

## Installation selon votre distribution

**Choisissez une seule méthode.** Pour éviter les doublons, n’installez pas le script universel par-dessus un RPM ou un DEB ; sauvegardez vos documents et fermez l’application avant toute mise à jour.

| Distribution | Méthode recommandée | Validation |
|---|---|---|
| Fedora 45 (KDE ou GNOME) | RPM | Recettes Linux Fedora réelles |
| Ubuntu, Debian, Linux Mint, Zorin OS, Pop!_OS et autres dérivées Debian | DEB | Paquet contrôlé ; installation complète par distribution à confirmer |
| Arch Linux, Manjaro, EndeavourOS | Script universel | Expérimental, dépendances à vérifier |
| openSUSE Tumbleweed ou Leap | Script universel | Expérimental |
| Rocky Linux, AlmaLinux, RHEL, CentOS Stream, autres dérivées RPM | Script universel | Expérimental ; Python ≥ 3.10 nécessaire |
| Autres Linux (Void, Gentoo, Alpine, etc.) | Script universel si les prérequis sont présents | Non validé |
| NixOS, distributions immuables (Silverblue, Kinoite, etc.), ARM et Windows | Pas de procédure d'installation complète validée | Ne pas supposer une compatibilité |

### 1. Télécharger et vérifier le bon fichier

Sur la [page officielle de la dernière version](https://github.com/ABBAS0181/dz-ia-studio/releases/latest), téléchargez **SHA256SUMS.txt** et le fichier correspondant à votre système dans le même dossier. Les exemples ci-dessous correspondent à l’édition Enseignants 9.10.10.2. Remplacez le nom de fichier par celui de l’édition et de la version réellement téléchargées ; utilisez toujours SHA256SUMS.txt de cette même publication. Ouvrez un terminal dans le dossier de téléchargement. On peut également télécharger avec `curl -fL -O` suivi de l'URL exacte de l'asset dans GitHub.

Les SHA-256 vérifient l'intégrité du téléchargement, pas une signature indépendante de l'auteur. Les paquets ne sont pas signés par une distribution. Ne désactivez pas le contrôle des signatures de votre gestionnaire de paquets ; n'installez pas si vous ne faites pas confiance à l'origine.

### 2. Fedora 45 (RPM)

```bash
f=dz-ia-studio-9.10.10.2-1.enseignants.fc45.noarch.rpm
awk -v f="$f" '$2 == f' SHA256SUMS.txt | sha256sum -c - && sudo dnf install "./$f"
```

Lancez ensuite `dz-ia-studio` ou l'application dans le menu. Les dépendances du paquet sont résolues par DNF. En cas de signature/métadonnées non acceptées, ne contournez pas la protection : utilisez la méthode universelle pour votre compte uniquement après vérification de l'origine.

### 3. Debian, Ubuntu, Linux Mint, Zorin OS, Pop!_OS (DEB)

```bash
f=dz-ia-studio_9.10.10.2-1.enseignants_all.deb
awk -v f="$f" '$2 == f' SHA256SUMS.txt | sha256sum -c - && sudo apt install "./$f"
```

Le DEB requiert Python ≥ 3.10 et les dépendances indiquées. Si APT les refuse, n'utilisez pas d'option de forçage ; consultez la méthode universelle ou signalez votre distribution/version.

### 4. Arch Linux, Manjaro, EndeavourOS

Sur une installation à jour, les paquets suivants fournissent les prérequis principaux de la fenêtre native. Consultez les avertissements de votre distribution avant la mise à jour complète.

```bash
sudo pacman -Syu --needed python python-gobject gtk4 webkitgtk-6.0 curl ffmpeg hunspell
```

Puis exécutez la procédure universelle ci-dessous. Pour les dérivées, vérifiez la disponibilité de ces mêmes noms dans leurs dépôts officiels.

### 5. openSUSE Tumbleweed / Leap

```bash
sudo zypper install python3 curl bash coreutils tar gzip hunspell
python3 --version
```

Python doit être au moins en version 3.10. GTK/WebKitGTK, les bindings Python GObject et les codecs multimédias doivent être disponibles selon votre édition ; utilisez les dépôts officiels et le [guide Zypper](https://documentation.suse.com/smart/systems-management/html/reference-zypper-install/index.html). Puis procédez avec l'installateur universel. Ne prenez pas le RPM Fedora pour openSUSE.

### 6. Rocky Linux, AlmaLinux, RHEL, CentOS Stream

```bash
sudo dnf install curl bash coreutils tar gzip hunspell
python3 --version
```

Le RPM Fedora n'est pas garanti compatible avec ces distributions. Utilisez la procédure universelle **seulement** si Python ≥ 3.10 est disponible comme `python3`, les dépendances sont installées et vous avez une session graphique. Ne remplacez pas le Python système pour satisfaire un prérequis ; si celui-ci manque, arrêtez l'installation.

### 7. Installateur universel (sans sudo, pour votre compte)

Pour les distributions citées ci-dessus, ou une autre distribution Linux compatible équipée de Python ≥ 3.10, Bash, curl, tar, gzip, coreutils, d'un navigateur ou de GTK/WebKitGTK et des outils nécessaires aux ateliers :

```bash
f=DZ-IA-Studio-9.10.10.2-enseignants.sh
awk -v f="$f" '$2 == f' SHA256SUMS.txt | sha256sum -c - && bash "$f" --check && bash "$f" --user --no-launch
```

Puis :

```bash
"$HOME/.local/bin/dz-ia-studio"
```

Pas besoin de `sudo` pour cette méthode. Les paquets d'interface, de correction et de multimédia restent à installer depuis les dépôts de votre distribution si absents. Ne lancez pas le script sur une distribution non validée sans avoir contrôlé les prérequis. L'intégration système, la capture, les codecs et l'inférence locale peuvent différer ; aucun modèle IA génératif n'est fourni dans l'édition Enseignants. Windows, macOS, Snap, AppImage et Flatpak ne disposent pas d'installateurs validés pour cette préversion.

Sources techniques : [gestionnaire Pacman](https://wiki.archlinux.org/title/Pacman), [WebKitGTK Arch](https://archlinux.org/packages/extra/x86_64/webkitgtk-6.0/), [Python GObject Arch](https://archlinux.org/packages/extra/x86_64/python-gobject/), [installation Zypper](https://documentation.suse.com/smart/systems-management/html/reference-zypper-install/index.html), [précautions Ubuntu sur les DEB externes](https://documentation.ubuntu.com/security/common-mistakes/deb-download-untrusted/).

**Bêta Linux :** vérifiez toujours les résultats de l'IA. Les services Cloud peuvent nécessiter un compte et être payants.

## Nouveauté 9.10.10.2 : DZ Adaptive Engine V1

Contrôleur adaptatif principal, diagnostic de la stratégie d’inférence effective et gestion des composants CPU/GPU compatibles. 948 tests logiciels du socle commun réussis ; six installateurs publics extraits et testés dans un profil vierge, avec contrôle du contrôleur adaptatif par défaut. Les optimisations spécifiques au matériel personnel ne sont pas distribuées ; aucun débit universel garanti. Les composants de référence compatibles restent installables depuis l’atelier Moteurs.

## Correctif 9.10.9.3

Menu des modèles locaux allégé, commandes moteur centralisées et diagnostics NemoChonk précisés. 95 tests ciblés et 17 contrôles WebKit natifs du menu moteur réussis ; neuf installateurs extraits et contrôlés. Les profils matériels privés ne sont pas distribués.

## Correctif 9.10.9.1

Budget mémoire cgroup corrigé sans abaisser les seuils de protection ; chargement Qwen4 et transition Chat/Word vérifiés sur Dell Fedora 45. Les 109 tests ciblés et 32 contrôles physiques ont réussi. Les éditions Public et Enseignants partagent le même noyau corrigé, sans moteurs spécifiques privés.

## Historique 123.2 : rendu vidéo et température

- Encodage H.264 Auto Intel VAAPI si le matériel et le pilote sont compatibles, ou CPU logiciel. Repli logiciel complet en cas d'erreur d'encodeur ; 8K logiciel. Autres conversions finales inchangées.
- Refroidissement adaptatif : pauses préventives et reprise du même processus de rendu lorsque la température baisse ; arrêt de sécurité à 92 °C conservé. Pas de reprise persistante après arrêt d'urgence.
- Deux essais courts 720p sur les deux encodeurs ; un export réel Full HD de 15 min 10 s a abouti sur le Dell de développement avec Intel VAAPI, sans repli. Pas de garantie universelle de vitesse ou de température ; le plafond de fréquence de ce Dell n'est pas distribué.
- Préversion Linux : autres distributions non validées en installation réelle, aucun installateur Windows.

## Correctifs 123.1 : montage vidéo

- Lecture de travail audio multipiste, reprise après clip muet, diagnostic « Son système » sans modification automatique du volume système.
- Reprise d'image, cadrage/redimensionnement de V1 et cadenas différenciés ; gestion des pistes et du curseur, import/export et choix des chemins.
- Planification jusqu'à six heures ; rendu continu actuellement plafonné à 60 minutes et 2 Gio, dépend du format et du matériel. Exports courts jusqu'à 8K selon configuration.
- La recette native filmée concerne principalement la version Perso. Les tests logiciels et la parité de l'édition Enseignants sont contrôlés séparément. Aucune garantie d'absence de bogues.

## Nouveautés 119.1 : atelier 03

- Stylo libre, composition de motifs hors ligne, dessin vectoriel assisté par IA et traçage d'une image de référence.
- 177 pictogrammes, tableaux et leçons animées ; transitions et protection des exports renforcées.
- Les modèles de texte produisent des schémas stylisés, pas des portraits photoréalistes garantis. Les modèles d’image lourds peuvent être très lents en local sur un ordinateur sans GPU adapté. Les fournisseurs Cloud, leurs quotas et clés d’accès peuvent changer.
- Recettes ciblées 119 : stylo, sauvegarde/réouverture, tableaux, formes, 3 formats de page et exports PNG/PDF/MP4 testés dans les éditions Perso et Public. Deux essais réels Qwen local pour dessins schématiques. Pas de validation Cloud réelle ni garantie de portrait détaillé.

## Une application pour préparer et créer
- Chat IA local et Cloud, rédaction et relecture.
- Traitement de texte, tableur, présentations et fiches pédagogiques.
- Visuels, cartes mentales, tableaux animés, montage vidéo et voix.
- 16 ateliers au service de notre travail quotidien.

Les contenus générés par IA doivent être vérifiés par l'enseignant. Ne partagez pas de données personnelles d'élèves sans autorisations.

## Conditions et licences
L'édition est gratuite : la revente des éléments originaux d'Abba Tou n'est pas autorisée sans accord écrit. Voir [LICENSE](LICENSE). Les composants tiers conservent leurs licences. Les notices et les sources correspondant aux fichiers distribués se trouvent dans les ZIP de la version choisie ; l'ancien fichier **SOURCES-TIERCES-123.2.zip** reste attaché à la [version historique](https://github.com/ABBAS0181/dz-ia-studio/releases/tag/9.10.8-123.2). Les droits déjà accordés sous MIT ou d'autres licences préexistantes restent intacts. Ce dépôt officiel est réservé à la diffusion ; il ne contient pas le dépôt privé de développement. Les installateurs Python contiennent du code consultable.

Pour améliorer l'application, je vous invite à signaler vos difficultés et suggestions dans les Issues, sans publier des informations sensibles. En cas de vulnérabilité, utilisez le signalement privé dans l'onglet Security lorsqu'il est disponible.

Abba Tou — DZ IA Studio

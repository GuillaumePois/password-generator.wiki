
<h1 align="center">🔐 Password Generator — Wiki</h1>

<p align="center">
  <strong>Documentation technique et guide d'utilisation</strong>
</p>

<p align="center">
  Version 1.0 — Linux & Windows
</p>

<p align="center">
  <img src="https://github.com/GuillaumePois/password-generator/raw/main/images/password-generator-windows.png" width="50%" alt="Password Generator">
</p>


---

<p align="center">
  <a href="https://github.com/GuillaumePois/password-generator/releases/latest/download/Password-Generator-Linux-v1.0.zip">
    <img src="https://img.shields.io/badge/Télécharger-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black">
  </a>
  <a href="https://github.com/GuillaumePois/password-generator/releases/latest/download/Password-Generator-Windows-v1.0.zip">
    <img src="https://img.shields.io/badge/Télécharger-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white">
  </a>
</p>



---

## 📑 Sommaire

- [Présentation du projet](#-présentation-du-projet)
- [Objectifs de sécurité](#-objectifs-de-sécurité)
- [Comprendre les attaques par force brute](#-comprendre-les-attaques-par-force-brute)
- [Compatibilité système](#-compatibilité-système)
- [Installation sous Linux](#-installation-sous-linux)
- [Installation sous Windows](#-installation-sous-windows)
- [Guide d'utilisation](#-guide-dutilisation)
- [Niveaux de sécurité](#-niveaux-de-sécurité)
- [Alphabets et caractères](#-alphabets-et-caractères)
- [Algorithme de génération](#-algorithme-de-génération)
- [Génération aléatoire cryptographique](#-génération-aléatoire-cryptographique)
- [Architecture du code source](#-architecture-du-code-source)
- [Entropie des mots de passe](#-entropie-des-mots-de-passe)
- [Tests de robustesse](#-tests-de-robustesse)
- [Confidentialité](#-confidentialité)
- [Limites du programme](#-limites-du-programme)
- [Résolution des problèmes](#-résolution-des-problèmes)
- [Bonnes pratiques de sécurité](#-bonnes-pratiques-de-sécurité)
- [Historique des versions](#-historique-des-versions)
- [Évolutions futures](#-évolutions-futures)

---

## 📖 Présentation du projet

**Password Generator** est un générateur de mots de passe conçu pour fonctionner entièrement en local, sans connexion Internet, sans service cloud et sans bibliothèque externe supplémentaire.

Le projet repose sur deux langages de scripting :

- **Bash**, pour les systèmes Linux.
- **PowerShell**, pour les systèmes Windows.

Le choix de ces langages permet de privilégier la compatibilité native avec les systèmes d'exploitation et de limiter les dépendances nécessaires au fonctionnement du programme.

Le projet s'inscrit également dans une démarche d'apprentissage et de perfectionnement des langages utilisés dans l'administration des systèmes informatiques.

### Philosophie du projet

- Sécurité.
- Simplicité.
- Confidentialité.
- Autonomie.
- Compatibilité native.
- Transparence du code source.

---

## 🎯 Objectifs de sécurité

L'objectif principal de Password Generator est de maximiser la résistance des mots de passe aux **attaques par force brute**, également appelées Brute Force Attacks.

Pour atteindre cet objectif, le programme repose sur plusieurs principes :

- Génération de mots de passe longs.
- Utilisation de plusieurs alphabets.
- Intégration de caractères Unicode.
- Utilisation de symboles spéciaux et mathématiques.
- Sélection aléatoire cryptographiquement sécurisée.
- Mélange aléatoire des caractères.
- Absence de mots ou de structures linguistiques prévisibles.

La combinaison de ces éléments vise à rendre la recherche exhaustive d'un mot de passe particulièrement coûteuse en ressources informatiques.

---

## 🛡️ Comprendre les attaques par force brute

### Qu'est-ce qu'une attaque par force brute ?

Une attaque par force brute consiste à tester systématiquement différentes combinaisons jusqu'à découvrir le mot de passe recherché.

Plus le nombre de combinaisons possibles est important, plus la recherche exhaustive devient coûteuse.

### Influence de la longueur

Dans un modèle théorique où chaque caractère est sélectionné indépendamment et uniformément dans un alphabet, le nombre de combinaisons est calculé ainsi :

**C = N^L**

Avec :

- **C** : nombre de combinaisons possibles.
- **N** : nombre de caractères disponibles.
- **L** : longueur du mot de passe.

### Exemples théoriques

| Alphabet | Longueur | Combinaisons possibles |
| :--- | :---: | ---: |
| 10 chiffres | 8 | 10^8 |
| 26 lettres | 8 | 26^8 |
| 62 caractères alphanumériques | 8 | 62^8 |
| 94 caractères ASCII imprimables hors espace | 12 | 94^12 |
| 94 caractères ASCII imprimables hors espace | 20 | 94^20 |
| 94 caractères ASCII imprimables hors espace | 32 | 94^32 |
| Alphabet théorique de 300 caractères | 32 | 300^32 |

Ces exemples illustrent l'influence considérable de la longueur et de la taille de l'alphabet.

Ils ne représentent pas directement le nombre de combinaisons du générateur, car celui-ci impose une répartition particulière entre les différentes familles de caractères.

### Influence de la diversité des caractères

Password Generator ne se limite pas aux caractères ASCII classiques.

Il utilise également :

- Des lettres latines accentuées.
- Des caractères cyrilliques.
- Des caractères grecs.
- Des symboles monétaires.
- Des symboles mathématiques.

Cette approche permet d'élargir l'espace de recherche par rapport à un générateur comparable utilisant des alphabets plus restreints.

### Limites de cette protection

La résistance aux attaques par force brute ne protège pas directement contre :

- Le phishing.
- Les logiciels malveillants.
- Les enregistreurs de frappe.
- Le vol de session.
- La réutilisation de mots de passe.
- Les fuites de données.
- La compromission d'un ordinateur.

Un mot de passe robuste doit donc être associé à de bonnes pratiques de cybersécurité.

---

## 💻 Compatibilité système

| Système | Langage | Fichier |
| :--- | :--- | :--- |
| Linux | Bash | `passwd.sh` |
| Windows 10 | PowerShell | `passwd.ps1` |
| Windows 11 | PowerShell | `passwd.ps1` |
| Windows | Batch — Lanceur | `passwd.bat` |

### Organisation du projet

<pre>
password-generator/
├── Linux/
│   └── passwd.sh
├── Windows/
│   ├── passwd.ps1
│   └── passwd.bat
├── images/
│   ├── password-generator.png
│   └── tests/
└── README.md
</pre>

---

## 🐧 Installation sous Linux

### Prérequis

- Bash.
- GNU Coreutils.
- GNU grep.
- Accès à `/dev/urandom`.
- Terminal compatible UTF-8.

Ces composants sont généralement disponibles sur les distributions Linux classiques.

### Installation

Télécharger le fichier `passwd.sh`.

Ouvrir un terminal dans le dossier contenant le programme.

Rendre le fichier exécutable :

<pre>
chmod +x passwd.sh
</pre>

### Lancement

<pre>
./passwd.sh
</pre>

Il est également possible de lancer directement le programme avec Bash :

<pre>
bash passwd.sh
</pre>

Aucun droit administrateur n'est nécessaire pour utiliser le générateur.

---

## 🪟 Installation sous Windows

### Prérequis

- Windows 10 ou Windows 11.
- Windows PowerShell 5.1.
- Terminal compatible Unicode.

Windows Terminal est recommandé pour obtenir un meilleur affichage des couleurs et des caractères Unicode.

### Fichiers nécessaires

| Fichier | Fonction |
| :--- | :--- |
| `passwd.ps1` | Code source du générateur |
| `passwd.bat` | Lanceur du programme |

### Lancement du programme

1. Télécharger les deux fichiers.
2. Placer les deux fichiers dans le même dossier.
3. Double-cliquer sur `passwd.bat`.

**Le générateur démarre automatiquement.**

Il n'est pas nécessaire de lancer manuellement PowerShell ni de modifier durablement sa configuration.

### Fonctionnement du lanceur Batch

Le fichier Batch contient les instructions nécessaires au démarrage du programme PowerShell.

<pre>
@echo off
title Password Generator v1.0
powershell.exe -NoLogo -NoProfile -ExecutionPolicy Bypass -File "%~dp0passwd.ps1"
</pre>

| Paramètre | Fonction |
| :--- | :--- |
| `@echo off` | Masque l'affichage des commandes Batch |
| `title` | Personnalise le titre de la fenêtre |
| `-NoLogo` | Masque le logo de démarrage PowerShell |
| `-NoProfile` | Ne charge pas les profils PowerShell |
| `-ExecutionPolicy Bypass` | Ignore la politique d'exécution pour ce processus |
| `-File` | Indique le script à exécuter |
| `%~dp0` | Récupère le dossier du fichier Batch |

Le paramètre `Bypass` ne modifie pas durablement la politique d'exécution du système.

Il doit uniquement être utilisé pour lancer un script dont le contenu a été vérifié et auquel l'utilisateur fait confiance.

Une politique de sécurité imposée par une organisation peut empêcher le lancement.

---

## ⌨️ Guide d'utilisation

Au démarrage, trois mots de passe sont automatiquement générés.

Chaque mot de passe correspond à un niveau de longueur différent.

### Commandes disponibles

| Touche | Action |
| :---: | :--- |
| **R** | Régénérer les trois mots de passe |
| **Q** | Quitter le programme |
| **Ctrl + C** | Interrompre le programme |

Il n'est pas nécessaire d'appuyer sur Entrée.

### Régénération

La touche R génère de nouveaux caractères pour les trois mots de passe.

Les longueurs déterminées au démarrage restent identiques jusqu'à la fermeture du programme.

### Fermeture

La touche Q permet de quitter normalement le générateur.

Le programme tente de restaurer les paramètres initiaux du terminal.

---

## 🔑 Niveaux de sécurité

| Niveau | Longueur minimale | Longueur maximale | Couleur |
| :--- | :---: | :---: | :---: |
| 🟢 Easy | 10 | 15 | Vert |
| 🟡 Medium | 20 | 25 | Jaune |
| 🔴 Secure | 30 | 35 | Rouge |

### Easy

Destiné aux situations dans lesquelles le service impose une longueur maximale relativement faible.

Ce niveau offre une résistance inférieure aux deux autres niveaux.

### Medium

Propose des mots de passe plus longs et constitue un compromis entre robustesse et compatibilité.

### Secure

Privilégie la résistance aux attaques par force brute grâce à une longueur comprise entre 30 et 35 caractères.

Ce niveau est recommandé lorsque le service utilisé accepte la longueur et les caractères générés.

Les appellations Easy, Medium et Secure correspondent aux profils de génération du programme et ne constituent pas une certification de sécurité.

---

## 🔤 Alphabets et caractères

Le programme utilise huit familles de caractères.

| Famille | Exemples |
| :--- | :--- |
| Lettres latines minuscules | `a b c d e f` |
| Lettres latines majuscules | `A B C D E F` |
| Chiffres | `0 1 2 3 4 5` |
| Lettres accentuées minuscules | `é à ç œ ü ñ` |
| Lettres accentuées majuscules | `É À Ç Œ Ü Ñ` |
| Lettres cyrilliques et grecques minuscules | `ж щ ю α β γ` |
| Lettres cyrilliques et grecques majuscules | `Ж Щ Ю Α Β Γ` |
| Symboles spéciaux et mathématiques | `@ # € ∞ √ ≠` |

### Alphabet latin minuscule

<pre>
abcdefghijklmnopqrstuvwxyz
</pre>

### Alphabet latin majuscule

<pre>
ABCDEFGHIJKLMNOPQRSTUVWXYZ
</pre>

### Chiffres

<pre>
0123456789
</pre>

### Lettres accentuées minuscules

<pre>
àâäæçéèêëîïôœùûüÿáíóúñöãõìòğışāēīōūǎăơưảạấầẩẫậắằẳẵặẻẽẹếềểễệỉĩịỏọốồổỗộớờởỡợủũụứừửữựýỳỷỹỵ
</pre>

### Lettres accentuées majuscules

<pre>
ÀÂÄÆÇÉÈÊËÎÏÔŒÙÛÜŸÁÍÓÚÑĀĒĪŌŪÖẞÃÕÌÒĞİŞǍĂƠƯẢẠẤẦẨẪẬẮẰẲẴẶẺẼẸẾỀỂỄỆỈĨỊỎỌỐỒỔỖỘỚỜỞỠỢỦŨỤỨỪỬỮỰÝỲỶỸỴ
</pre>

### Alphabet cyrillique et grec minuscule

<pre>
абвгдеёжзийклмнопрстуфхцчшщъыьэюяґєіїђјљњћџәғқңөұүһαβγδεζηθικλμνξοπρστυφχψω
</pre>

### Alphabet cyrillique et grec majuscule

<pre>
АБВГДЕЁЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯҐЄІЇЂЈЉЊЋЏӘҒҚҢӨҰҮҺΑΒΓΔΕΖΗΘΙΚΛΜΝΞΟΠΡΣΤΥΦΧΨΩ
</pre>

### Symboles spéciaux et mathématiques

<pre>
!@#$%^&amp;*()-_+=[]{}:;,.?/&lt;&gt;|~€£¥¢§©®°µ±×÷‰∞≠≤≥√∑∏∫∂∆∇∈∉∩∪≈≡¬
</pre>

---

## ⚙️ Algorithme de génération

### Étape 1 — Détermination des longueurs

Au démarrage du programme, une longueur aléatoire est sélectionnée pour chacun des trois niveaux.

- Easy : entre 10 et 15 caractères.
- Medium : entre 20 et 25 caractères.
- Secure : entre 30 et 35 caractères.

### Étape 2 — Répartition des caractères

La longueur sélectionnée est divisée par huit.

Le résultat est arrondi à l'entier inférieur.

<pre>
nombre_caractere = longueur / 8
</pre>

Ce nombre détermine la quantité de caractères à sélectionner dans chacune des sept premières familles.

Le nombre de symboles spéciaux est ensuite calculé :

<pre>
reste = longueur - (nombre_caractere × 7)
</pre>

### Exemple pour un mot de passe de 31 caractères

<pre>
nombre_caractere = 31 / 8 = 3

reste = 31 - (3 × 7)
reste = 10
</pre>

| Famille | Nombre de caractères |
| :--- | ---: |
| Lettres latines minuscules | 3 |
| Lettres latines majuscules | 3 |
| Chiffres | 3 |
| Lettres accentuées minuscules | 3 |
| Lettres accentuées majuscules | 3 |
| Lettres cyrilliques et grecques minuscules | 3 |
| Lettres cyrilliques et grecques majuscules | 3 |
| Symboles spéciaux | 10 |
| **Total** | **31** |

### Étape 3 — Sélection aléatoire

Chaque caractère est sélectionné aléatoirement dans sa famille.

Un même caractère peut être sélectionné plusieurs fois.

### Étape 4 — Concaténation

Les différentes chaînes sont regroupées afin de former un mot de passe complet.

### Étape 5 — Mélange

Les caractères sont mélangés afin de ne pas conserver l'ordre initial des familles.

### Étape 6 — Affichage

Le mot de passe final est affiché dans le terminal avec sa longueur et son niveau.

### Schéma de fonctionnement

<pre>
Démarrage du programme
          |
          v
Sélection des longueurs
          |
          v
Répartition des caractères
          |
          v
Sélection aléatoire
          |
          v
Concaténation des chaînes
          |
          v
Mélange des caractères
          |
          v
Affichage des mots de passe
          |
          v
Attente d'une commande
          |
     +----+----+
     |         |
     R         Q
     |         |
Régénérer    Quitter
</pre>

---

## 🎲 Génération aléatoire cryptographique

### Version Linux — Bash

La sélection des caractères repose sur :

<pre>
/dev/urandom
</pre>

Cette interface du noyau Linux fournit des données pseudo-aléatoires adaptées aux usages cryptographiques.

La commande utilisée pour sélectionner un index aléatoire est :

<pre>
shuf --random-source=/dev/urandom
</pre>

Cette méthode remplace l'utilisation de la variable Bash `RANDOM`, qui n'est pas destinée aux usages cryptographiques.

Le mélange final est effectué avec la commande `shuf`.

Dans la version 1.0, la source aléatoire n'est pas explicitement spécifiée pour ce mélange final.

### Version Windows — PowerShell

La version Windows repose sur la classe .NET :

<pre>
System.Security.Cryptography.RandomNumberGenerator
</pre>

Cette classe permet de générer des nombres aléatoires adaptés aux usages cryptographiques.

### Prévention du biais modulo

Une simple opération modulo appliquée à un nombre aléatoire peut introduire un biais statistique lorsque la plage de départ n'est pas divisible par la taille de l'alphabet.

La version PowerShell utilise une méthode de rejet afin d'éviter ce biais.

### Algorithme Fisher-Yates

Le mélange des caractères repose sur l'algorithme Fisher-Yates.

Son principe consiste à parcourir un tableau de caractères et à échanger chaque élément avec un élément sélectionné aléatoirement parmi les positions restantes.

Lorsque les index sont sélectionnés uniformément, chaque permutation est équiprobable.

### Comparatif technique

| Fonctionnalité | Bash | PowerShell |
| :--- | :--- | :--- |
| Source cryptographique | `/dev/urandom` | `RandomNumberGenerator` |
| Sélection des caractères | `shuf` | Index aléatoire |
| Mélange final | `shuf` | Fisher-Yates |
| Unicode | Oui | Oui |
| Fonctionnement local | Oui | Oui |

---

## 🧩 Architecture du code source

Le programme repose sur plusieurs fonctions afin de faciliter sa compréhension et sa maintenance.

| Fonction Bash | Fonction PowerShell | Rôle |
| :--- | :--- | :--- |
| `generer_chaine` | `Generer-Chaine` | Sélection des caractères |
| `generer_password` | `Generer-Password` | Construction du mot de passe |
| `affichage` | `Affichage` | Gestion de l'interface |
| `restaurer_terminal` | `Restaurer-Terminal` | Restauration du terminal |
| `shuf` | `Random-Index` | Sélection d'un index aléatoire |

### Fonction generer_chaine

Cette fonction reçoit deux paramètres :

- L'alphabet à utiliser.
- Le nombre de caractères à générer.

Elle sélectionne les caractères aléatoirement et retourne la chaîne obtenue.

### Fonction generer_password

Cette fonction reçoit la longueur souhaitée.

Elle calcule la répartition des caractères, appelle les fonctions de génération, concatène les résultats et mélange les caractères.

### Fonction affichage

Cette fonction gère :

- L'effacement du terminal.
- L'affichage du titre.
- La génération des trois mots de passe.
- L'affichage des longueurs.
- La gestion des couleurs.
- L'affichage des commandes disponibles.

### Fonction restaurer_terminal

Cette fonction tente de restaurer les couleurs et les paramètres du terminal lors de la fermeture normale du programme.

### Gestion de l'interface

| Élément | Valeur |
| :--- | :--- |
| Couleur de fond souhaitée | `#0D1B2A` |
| Couleur du texte souhaitée | `#FFFFFF` |
| Encadrement | Cyan |
| Niveau Easy | Vert |
| Niveau Medium | Jaune |
| Niveau Secure | Rouge |

Le rendu peut varier selon le terminal et la police utilisés.

---

## 📊 Entropie des mots de passe

L'entropie permet de mesurer l'incertitude associée à la génération d'un mot de passe.

Dans un modèle de génération uniforme et indépendante, elle peut être calculée avec la formule :

**H = L × log2(N)**

Avec :

- **H** : entropie exprimée en bits.
- **L** : longueur du mot de passe.
- **N** : taille de l'alphabet.

### Exemples théoriques

| Alphabet | Longueur | Entropie approximative |
| :--- | :---: | ---: |
| 26 caractères | 8 | 37,6 bits |
| 62 caractères | 12 | 71,5 bits |
| 94 caractères | 15 | 98,3 bits |
| 94 caractères | 25 | 163,9 bits |
| 94 caractères | 35 | 229,4 bits |
| 300 caractères | 35 | 288 bits |

Ces valeurs sont des exemples mathématiques théoriques.

Password Generator impose une répartition entre les familles de caractères.

Son entropie réelle doit donc être calculée en tenant compte de cette répartition, de la taille de chaque famille et de la méthode de mélange.

Les valeurs présentées ne constituent pas une mesure de l'entropie réelle du programme.

---

## 🧪 Tests de robustesse

Un mot de passe de 31 caractères, correspondant au niveau Secure, a été soumis à plusieurs outils de vérification de robustesse.

### Résultats obtenus

| Outil | Robustesse | Temps estimé |
| :--- | :---: | :--- |
| Académie de Bordeaux | Très fort | Plusieurs siècles |
| Bitwarden | Fort | Des siècles |
| Kaspersky | Bon mot de passe | Non indiqué |
| Mailinblack | Très fort | Bien au-delà de l'âge de l'univers |
| NordPass | Fort | Des siècles |
| PasswordMonster | Très fort | 7 millions de billions de billions de billions d'années |

Les six outils ont attribué une évaluation positive au mot de passe testé.


### Captures des résultats

  <img src="https://raw.githubusercontent.com/GuillaumePois/password-generator/main/images/password-generator-academie-de-bordeaux.png" width="100%" alt="Test Académie de Bordeaux">

  <img src="https://raw.githubusercontent.com/GuillaumePois/password-generator/main/images/password-generator-bitwarden.png" width="100%" alt="Test Bitwarden">

  <img src="https://raw.githubusercontent.com/GuillaumePois/password-generator/main/images/password-generator-kaspersky.png" width="100%" alt="Test Kaspersky">

  <img src="https://raw.githubusercontent.com/GuillaumePois/password-generator/main/images/password-generator-mailinblack.png" width="100%" alt="Test Mailinblack">

  <img src="https://raw.githubusercontent.com/GuillaumePois/password-generator/main/images/password-generator-nordpass.png" width="100%" alt="Test NordPass">

  <img src="https://raw.githubusercontent.com/GuillaumePois/password-generator/main/images/password-generator-passwordmonster.png" width="100%" alt="Test PasswordMonster">



### Interprétation des résultats

Les différences entre les estimations s'expliquent notamment par :

- Les méthodes de calcul utilisées.
- Les hypothèses concernant la puissance informatique.
- Les algorithmes d'estimation.
- La prise en compte des caractères Unicode.
- Les hypothèses relatives au stockage des mots de passe.
- La distinction entre attaques en ligne et hors ligne.

Ces résultats illustrent la robustesse estimée du mot de passe testé.

Ils ne constituent pas une certification, un audit indépendant du code source ou une garantie de sécurité absolue.

**Important :** ne jamais soumettre un mot de passe réellement utilisé à un outil de vérification en ligne.

---

## 🔏 Confidentialité

Password Generator fonctionne entièrement sur l'ordinateur de l'utilisateur.

Le programme ne nécessite :

- Aucun compte utilisateur.
- Aucun serveur distant.
- Aucune API externe.
- Aucune connexion Internet.
- Aucun service cloud.
- Aucune publicité.
- Aucune télémétrie intégrée.

Les mots de passe ne sont pas volontairement enregistrés dans un fichier par le programme.

Cependant, ils peuvent rester temporairement présents dans la mémoire du processus ou dans l'historique d'affichage du terminal.

Le programme ne garantit pas leur effacement sécurisé de la mémoire.

---

## ⚠️ Limites du programme

### Compatibilité Unicode

Certains sites Internet et logiciels peuvent refuser :

- Les lettres accentuées.
- Les caractères cyrilliques.
- Les caractères grecs.
- Les symboles mathématiques.
- Les mots de passe dépassant une certaine longueur.

Certains services peuvent également normaliser les caractères Unicode ou appliquer des restrictions exprimées en octets plutôt qu'en caractères.

### Répartition des caractères

La répartition entre les familles est déterminée par l'algorithme.

Un attaquant connaissant le code source peut tenir compte de cette structure dans sa stratégie de recherche.

Le calcul de la robustesse doit donc prendre en compte cette contrainte.

### Affichage en clair

Les mots de passe sont affichés directement dans le terminal.

Il est recommandé de ne pas utiliser le programme pendant un partage d'écran ou un enregistrement vidéo.

### Absence d'audit indépendant

Le projet n'a pas fait l'objet d'un audit de sécurité indépendant.

### Gestion des mots de passe

Password Generator est un générateur et non un gestionnaire de mots de passe.

Il ne propose pas de coffre-fort chiffré ni de synchronisation des identifiants.

---

## 🔧 Résolution des problèmes

### Linux — Permission refusée

Rendre le fichier exécutable :

<pre>
chmod +x passwd.sh
</pre>

### Linux — Caractères Unicode incorrects

Vérifier que le système utilise un environnement UTF-8 :

<pre>
locale
</pre>

Vérifier également la compatibilité de la police du terminal.

### Windows — Exécution des scripts désactivée

Lancer le programme en double-cliquant sur :

<pre>
passwd.bat
</pre>

Ne pas lancer directement le fichier `passwd.ps1` si la politique d'exécution le bloque.

### Windows — Caractères incorrects ou erreurs de syntaxe

Vérifier que le fichier PowerShell est enregistré en :

**UTF-8 avec BOM**

Cet encodage permet à Windows PowerShell 5.1 d'interpréter correctement les caractères Unicode du script.

### Windows — Couleur de fond incorrecte

Utiliser de préférence Windows Terminal.

Certains terminaux ne prennent pas en charge toutes les séquences ANSI utilisées pour personnaliser les couleurs.

### Un site refuse le mot de passe

Vérifier les restrictions du service concernant :

- La longueur maximale.
- Les caractères autorisés.
- La prise en charge d'Unicode.

Ne pas supprimer systématiquement des caractères d'un mot de passe pour contourner ces restrictions.

Utiliser plutôt un générateur compatible avec les exigences du service.

### Le programme ne répond plus

Utiliser la combinaison de touches :

<pre>
Ctrl + C
</pre>

---

## 🔒 Bonnes pratiques de sécurité

- Utiliser un mot de passe différent pour chaque service.
- Privilégier les mots de passe longs et aléatoires.
- Utiliser un gestionnaire de mots de passe sécurisé.
- Activer l'authentification multifacteur.
- Ne jamais communiquer ses mots de passe.
- Ne jamais réutiliser un mot de passe compromis.
- Ne jamais utiliser un mot de passe visible dans une capture publique.
- Ne jamais tester un mot de passe réellement utilisé sur un site Internet.
- Maintenir son système d'exploitation à jour.
- Utiliser un ordinateur de confiance.
- Privilégier les passkeys lorsque le service les propose.

---

## 📝 Historique des versions

### Version 1.0 — Linux

- Développement en Bash.
- Interface terminal colorée.
- Trois niveaux de génération.
- Intégration des alphabets étendus.
- Prise en charge des caractères Unicode.
- Sélection cryptographique via `/dev/urandom`.
- Régénération des mots de passe.
- Restauration du terminal.

### Version 1.0 — Windows

- Adaptation du programme en PowerShell.
- Utilisation de `RandomNumberGenerator`.
- Prévention du biais modulo.
- Mélange Fisher-Yates.
- Conservation du design de la version Linux.
- Prise en charge des caractères Unicode.
- Création d'un lanceur Batch.
- Lancement par simple double-clic.

---

## 🚀 Évolutions futures

Les fonctionnalités suivantes sont envisagées :

- [ ] Interface graphique Windows en C#.
- [ ] Personnalisation de la longueur.
- [ ] Sélection des familles de caractères.
- [ ] Mode de compatibilité ASCII.
- [ ] Copie dans le presse-papiers.
- [ ] Interface multilingue.
- [ ] Calcul de l'entropie réelle.
- [ ] Tests statistiques de la génération.
- [ ] Tests automatisés.
- [ ] Harmonisation des sources aléatoires.
- [ ] Audit du code source.
- [ ] Amélioration de la compatibilité des terminaux.

---

## 🤝 Contribution

Les suggestions d'amélioration, signalements de problèmes et propositions d'évolution sont les bienvenus.

Pour signaler un problème, utiliser la section Issues du dépôt GitHub.

Merci de préciser :

- Le système d'exploitation.
- La version du programme.
- Le terminal utilisé.
- La description du problème.
- Les étapes permettant de reproduire le problème.

Ne jamais joindre de véritable mot de passe à un signalement.

---

## 🔗 Liens utiles

- [Dépôt GitHub](https://github.com/GuillaumePois/password-generator)
- [Signaler un problème](https://github.com/GuillaumePois/password-generator/issues)
- [Documentation Bash](https://www.gnu.org/software/bash/manual/)
- [Documentation PowerShell](https://learn.microsoft.com/fr-fr/powershell/)
- [Documentation RandomNumberGenerator](https://learn.microsoft.com/dotnet/api/system.security.cryptography.randomnumbergenerator)

---

## 👨‍💻 Auteur

Développé par [Guillaume Pois](https://github.com/GuillaumePois).

<p align="center">
<strong>Simplicité • Sécurité • Confidentialité • Autonomie</strong>
</p>

<p align="center">
<em>Your passwords. Your computer. Your privacy.</em>
</p>

<p align="center">
⭐ Si ce projet vous plaît, n'hésitez pas à lui attribuer une étoile sur GitHub !
</p>

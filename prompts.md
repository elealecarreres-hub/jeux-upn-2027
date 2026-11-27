# Traçabilité et Journal des Prompts — Les Jeux de l'UPN

**Projet :** Site web événementiel pour *Les Jeux de l'UPN* (2 avril 2027 - Université Paris Nanterre)  
**Formation :** Master 2 MELS (STAPS)  
**LLM utilisé :** Gemini (Google)  

---

## Étape 1 : Stratégie, Cible et Structure du site

### Prompt 1 — Cadrage et arborescence
> **Prompt :** « Salut, je dois créer un site web pour un événement sportif étudiant à l'Université Paris Nanterre qui s'appelle "Les Jeux de l'UPN" (le 2 avril 2027), organisé par notre promo de M2 MELS STAPS. L'objectif est d'attirer un maximum d'étudiants et de personnels du campus pour une journée sportive et inclusive (tournois + animations handisport/ludiques) et de les faire s'inscrire via un Google Forms. Peux-tu m'aider à définir le persona principal, la proposition de valeur, et me proposer une structure claire en 6 pages avec un menu de navigation logique ? »

* **Analyse (Apports et corrections) :**  
  Gemini m'a aidé à clarifier le positionnement autour de l'accessibilité (gratuité, ouverture à tous les niveaux) et à découper le site en 6 pages cohérentes. J'ai dû renommer une des pages proposées ("Stratégie & KPI") en "Informations" pour respecter exactement les intitulés imposés par la consigne, et adapter le ton pour qu'il fasse moins "corporate" et plus étudiant.

---

## Étape 2 : Création de la base HTML et CSS

### Prompt 2 — Squelette HTML et charte graphique CSS
> **Prompt :** « Génère-moi le code d'un fichier HTML5 complet avec un menu de 6 liens (Accueil, Activités, Programme, Informations, FAQ & Contact, Inscription) ainsi qu'une feuille de style CSS externe (`css/style.css`). Contraintes : le site doit être responsive (adaptatif sur mobile) et utiliser nos couleurs officielles : un violet profond (#4B308E), du vert pastel (#DCEBD2) et du blanc. »

* **Analyse (Apports et corrections) :**  
  Ce prompt m'a donné une base propre avec un header fixe, un conteneur central blanc et des boutons bien stylisés. En testant le code sur mes différents fichiers dans Sublime Text, j'ai dû corriger la classe `.active` du menu qui restait parfois sur deux onglets en même temps lors de mes copier-coller, et ajuster l'affichage du menu sur petit écran.

---

## Étape 3 : Rédaction des contenus et code page par page

### Prompt 3 — Contenu des pages Activités et FAQ / Équipe organisatrice
> **Prompt :** « Rédige le code HTML complet de la page `activites.html` en séparant les tournois inter-équipes (volley, basket 3x3 avec initiation basket fauteuil, relais solidaire) et les animations ludiques (foot bulle, baby-foot humain, échecs, photo booth). Fais-moi aussi la page `faq.html` en ajoutant une section pour présenter notre équipe organisatrice (les étudiants du M2 MELS STAPS de Nanterre). »

* **Analyse (Apports et corrections) :**  
  L'IA m'a permis de structurer rapidement les listes d'activités et la présentation de notre formation sans formulations trop génériques. En relisant mon code sur `activites.html`, j'ai remarqué qu'une balise `</main>` était fermée trop tôt, ce qui faisait sortir la moitié de mes activités hors du cadre blanc central : j'ai donc corrigé l'imbrication des balises `<section>`.

### Prompt 4 — Formulation pour le Google Forms et page Inscription
> **Prompt :** « J'ai besoin d'une question pour mon Google Forms d'inscription : je veux que les capitaines puissent inscrire une équipe complète, mais je ne veux pas bloquer les étudiants seuls qui n'ont pas d'équipe. Comment tourner la question et les choix de réponses pour leur dire qu'on formera des équipes sur place avec les inscrits en solo ? Génère aussi le code HTML de ma page `formulaire.html` avec le bouton vers le Forms et un rappel RGPD. »

* **Analyse (Apports et corrections) :**  
  La formulation proposée pour le Google Forms est super claire et rassurante pour les participants individuels, tout en nous facilitant la logistique le jour J. Sur la page `formulaire.html`, j'ai vérifié et adapté le texte du rappel RGPD pour qu'il corresponde bien au cadre d'un événement universitaire à Nanterre et intégré mon vrai lien de formulaire.

---

## Étape 4 : Ajustements visuels et intégration des médias

### Prompt 5 — Réglage de la taille et du cadrage des photos
> **Prompt :** « J'ai intégré nos propres photos de l'édition précédente de l'événement dans mon dossier `images/`, mais elles s'affichent beaucoup trop grandes et dépassent de l'écran. En plus, sur ma photo de basket 3x3, le haut est coupé et on ne voit plus le ballon. Comment modifier mon CSS pour qu'elles soient bien centrées, compactes et affichées en entier ? »

* **Analyse (Apports et corrections) :**  
  Gemini m'a indiqué comment contraindre la largeur maximale des classes `.hero-img` et `.sport-img` et les centrer proprement dans le cadre blanc. Pour la photo du basket 3x3, j'ai dû remplacer `object-fit: cover` par `object-fit: contain` afin d'éviter le rognage automatique et conserver le panier et le ballon visibles en haut de l'image.
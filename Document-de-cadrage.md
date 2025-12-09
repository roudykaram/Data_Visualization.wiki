![alt](url)# Visualiser les patterns d'usage et de bien-être associés aux réseaux sociaux

## 1. Quel est le problème abordé / à quel besoin répondez-vous ?

L'usage des réseaux sociaux est souvent présenté comme potentiellement impactant pour la santé mentale, mais la majorité des analyses se limite à des comparaisons globales ou à des conclusions causales simplistes. Notre objectif n'est pas d'expliquer "les réseaux sociaux causent l'anxiété", mais d'explorer comment les patterns d'usage (intensité, temporalité, plateforme préférée) coïncident avec des variations du bien-être émotionnel (stress, anxiété, qualité du sommeil).

Nous cherchons à offrir une visualisation nuancée, permettant d'identifier :

- des séquences temporelles usage → anxiété → re-usage,
- des profils d'usage sain / usage à risque,
- et des différences de distributions entre plateformes (TikTok, Instagram, X).

Le besoin auquel nous répondons : permettre aux utilisateurs, chercheurs ou éducateurs de comprendre les dynamiques et patterns, sans tomber dans la causalité directe, afin d'informer la prévention et la prise de conscience autour des usages numériques.

## 2. À qui s'adresse la visualisation ? Quelles tâches seront effectuées ?

### Public cible

- Jeunes adultes et étudiants
- Professionnels de la prévention numérique
- Chercheurs ou enseignants étudiant les comportements numériques
- Utilisateurs curieux de comprendre leur propre usage

### Tâches que le projet permettra d'effectuer

**Tâche 1 — Identifier des patterns temporels d'usage et d'anxiété**

Ex : visualiser si certains moments de la journée correspondent à des pics d'usage ou à des fluctuations émotionnelles.

Importance : Ces dynamiques ne sont pas visibles via des moyennes globales.

**Tâche 2 — Comparer les profils émotionnels selon la plateforme (TikTok, Instagram, etc.)**

Ex : comparer la distribution du stress ou de l'humeur après usage selon la plateforme la plus utilisée.

Importance : permet une analyse nuancée au-delà des stéréotypes sur les plateformes.

**Tâche 3 — Identifier un profil d'usage "sain" ou "à risque"**

Ex : repérer des signaux d'usage excessif (notion du temps, usage nocturne, culpabilité).

Importance : sensibilisation et compréhension comportementale.

## 3. Sources de données choisies

Notre projet combine deux sources de données complémentaires :

### A. Dataset Kaggle utilisé

**Variables disponibles**

- user_id
- age
- gender
- daily_screen_time
- sleep_quality
- stress_level
- days_without_social_media
- exercise_frequency_per_week
- social_media_platform (plateforme principale)
- happiness_index

**Intérêts**

- Données propres et structurées
- Variables pertinentes pour :
  - comparer les plateformes
  - relier usage global et bien-être général
  - analyser les facteurs protecteurs (exercice, sommeil)

**Limites**

Ce dataset manque de données essentielles pour nos trois questions :

- Pas de données temporelles (usage par heure / moment)
- Pas d'émotions instantanées (anxiété après usage, humeur liée à l'usage)
- Pas de mesures d'usage excessif
- Pas d'informations sur les activités effectuées sur les réseaux
- Pas d'usage nocturne ou avant sommeil

Il était impossible d'étudier le cycle usage → anxiété → usage avec Kaggle seul.
Impossible également d'analyser un "usage sain / usage à risque".

### B. Données collectées via notre questionnaire 

**Données ajoutées**

#### 1. Données temporelles d'usage

- Moment de la journée d'usage (matin, après-midi, soir, nuit)
- Usage avant de dormir
- Usage nocturne (après 23h)

Permet de créer des visualisations temporelles (multi-line time series).

#### 2. Données émotionnelles instantanées

- Humeur après usage (relaxé(e), stressé(e), anxieux(se), distrait(e)…)
- Effet perçu du réseau le plus utilisé sur l'humeur
- Anxiété perçue après usage
- Usage des réseaux lorsqu'on se sent anxieux

Permet de visualiser des patterns émotionnels, sans causalité.

#### 3. Plateformes réellement utilisées

- Liste des réseaux utilisés
- Réseau le plus utilisé
- Réseau utilisé en deuxième
- Activités faites sur les réseaux (scrolling, DM, publication…)

Permet une comparaison réelle TikTok vs Instagram vs X.

#### 4. Usage excessif

- Perte de notion du temps
- Obligation de vérifier les notifications
- Usage nocturne fréquent
- Tentatives de réduction infructueuses
- Sentiment de culpabilité
- Impact sur productivité / études

Permet de construire un score d'usage sain vs à risque.

**Intérêt global du questionnaire**

Le questionnaire comble exactement les lacunes du dataset Kaggle.
Il permet :

- de mesurer l'usage excessif,
- d'ajouter une dimension temporelle,
- d'introduire l'émotion instantanée liée à l'usage,
- d'analyser les pratiques (scroll, DM, publication),
- d'étudier les motivations et conséquences personnelles.

## 4. Travaux importants liés au projet

### Travail 1 — Pew Research (2015)

https://www.pewresearch.org/internet/2015/01/15/psychological-stress-and-social-media-use-2/

**Apport :** Cette étude montre que le stress lié aux réseaux sociaux dépend fortement du contexte, du genre et du type de plateforme. Elle met aussi en avant la variabilité émotionnelle des utilisateurs, un point central dans nos visualisations.

**Amélioration :** L'étude ne propose aucune analyse temporelle ni mesure d'usage excessif, ce qui limite l'observation des patterns quotidiens.

### Travail 2 — Cogent University — Impact of Social Media on Mental Health

https://www.cogentuniversity.com/post/the-impact-of-social-media-on-mental-health

**Apport :** Il met aussi en lumière des mécanismes émotionnels qui expliquent pourquoi certains usages peuvent devenir problématiques.

**Amélioration :** Ce travail pourrait être renforcé par l'utilisation de données quantitatives ou de visualisations permettant de mesurer l'intensité et la fréquence des effets décrits.

### Travail 3 — Études Pew Research sur l'usage des réseaux

https://www.pewresearch.org/internet/2022/11/16/connection-creativity-and-drama-teen-life-on-social-media-in-2022/

**Apport :** L'article offre un profil détaillé des usages des réseaux sociaux par les adolescents — connexion, créativité, soutien social — avec des données chiffrées.

**Amélioration :** Il pourrait être enrichi en explorant plus en profondeur l'impact émotionnel et psychologique, notamment le stress ou l'anxiété que les « drames » en ligne génèrent.

## 5. Organisation

### Communication

- WhatsApp pour discussions rapides
- GitHub + Project Board (issues, milestones)
- Réunions hebdomadaires

### Rôles

- Collecte & nettoyage des données : Roudy, Jane et Sarra
- Design & esquisses : Roudy, Jane et Sarra
- Développement des visualisations (D3.js) : Roudy, Jane et Sarra
- Analyse et interprétation : Roudy, Jane et Sarra
- Documentation GitHub : Roudy, Jane et Sarra

### Sessions prévues

- 1 session par semaine + travail autonome
- Semaine intense avant la soutenance de janvier

## 6. Inclusion des esquisses finales
![photo1](https://github.com/user-attachments/assets/01432ce5-8451-4dcc-a58b-9204e1822147)
![photo3](https://github.com/user-attachments/assets/c68b0f9e-1d2b-46f1-bbf1-9bbeeea60610)
![photo2](https://github.com/user-attachments/assets/014716ef-384e-4230-81cc-9d3602296b73)


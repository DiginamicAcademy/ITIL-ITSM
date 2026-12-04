# Syllabus : ITIL, ITSM et GLPI

## 1. Fiche signalétique

| Rubrique | Valeur |
|---|---|
| Intitulé | ITIL, ITSM et GLPI |
| Durée | 1 jour, soit 7 heures |
| Titre et bloc visés | TP "Technicien supérieur systèmes et réseaux" (RNCP42463), bloc BC01 "Assurer le support aux utilisateurs" ; TP "Administrateur d'infrastructures sécurisées" (RNCP37680), bloc BC01 "Administrer et sécuriser les infrastructures" |
| Version du cours documentée | v1.0.2 |
| Dépôt du cours | <https://github.com/DiginamicAcademy/ITIL-ITSM> |

## 2. Public visé

Le module s'adresse aux apprenants qui préparent l'un des deux titres professionnels visés, dans le cadre de leur bloc 1 :

- TP "Technicien supérieur systèmes et réseaux" (RNCP42463), bloc BC01 "Assurer le support aux utilisateurs" ;
- TP "Administrateur d'infrastructures sécurisées" (RNCP37680), bloc BC01 "Administrer et sécuriser les infrastructures".

## 3. Prérequis

- Disposer d'une machine virtuelle ou d'un serveur Debian accessible en SSH pour les travaux pratiques.
- Savoir utiliser un terminal en ligne de commande et un navigateur web.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin du module, vous saurez :

1. Présenter ITIL et employer son vocabulaire : CI, CMDB, SLA, backlog, base de connaissances.
2. Prioriser un ticket à partir de son urgence et de son impact, et en déduire le niveau de service.
3. Distinguer incident, demande, problème et changement.
4. Décrire l'organisation d'un centre de services : niveaux de support, escalade, rôles.
5. Dérouler le processus de gestion d'un incident.
6. Situer les principales solutions d'ITSM.
7. Installer GLPI sur une pile LAMP et y gérer incidents, problèmes et changements.

### Contribution aux blocs RNCP

Le cours travaille les compétences suivantes des blocs déclarés :

- **RNCP42463, bloc BC01 "Assurer le support aux utilisateurs"**
  - Apporter une assistance technique
- **RNCP37680, bloc BC01 "Administrer et sécuriser les infrastructures"**
  - Appliquer les bonnes pratiques dans l'administration des infrastructures
  - Administrer et sécuriser les infrastructures systèmes

## 5. Programme

| Horaire | Durée | Séquence | Contenu |
|---|---|---|---|
| 09 h 00 - 10 h 30 | 1 h 30 | 1. ITIL : concepts et vocabulaire | Terminologie ITIL (CI, CMDB, base de connaissances, SLA, backlog), matrice des priorités urgence x impact, niveaux de service, distinction entre incident, demande, problème et changement ; questions de vérification des acquis. |
| 10 h 30 - 10 h 45 | 15 min | Pause | |
| 10 h 45 - 12 h 15 | 1 h 30 | 2. Le centre de services | Niveaux de support N1 à N3 et escalade, responsabilités du centre de services, rôles front office, back office, coordinateur et SDM, étapes du processus de gestion d'un incident ; questions de vérification des acquis. |
| 12 h 15 - 13 h 15 | 1 h | Pause déjeuner | |
| 13 h 15 - 13 h 45 | 30 min | 3. ITSM et solutions du marché | Définition de l'ITSM et de ses composants, comparaison d'ITIL et de l'ITSM, positionnement de ServiceNow, Jira Service Management et GLPI. |
| 13 h 45 - 15 h 15 | 1 h 30 | 4. GLPI : installation | Installation d'une pile LAMP sur Debian, préparation de la base MariaDB, déploiement de GLPI, première connexion et sécurisation des comptes par défaut ; exercice d'installation sur machine virtuelle. |
| 15 h 15 - 15 h 30 | 15 min | Pause | |
| 15 h 30 - 17 h 30 | 2 h | 5. GLPI : utilisation | Création, suivi et clôture d'un ticket d'incident ; gestion d'un problème et analyse des causes par les 5 pourquoi ; conduite d'une demande de changement avec plan de retour arrière ; documentation dans la base de connaissances ; exercice sur l'instance GLPI. |

**Volume d'enseignement : 7 heures.**

## 6. Méthodes pédagogiques

- Apports structurés appuyés sur des tableaux de synthèse et des schémas de processus.
- Questions de vérification des acquis avec correction après les chapitres 1 à 3.
- Travaux pratiques individuels sur machine virtuelle Debian et sur une instance GLPI.

## 7. Moyens

- Support de cours en Markdown, organisé en cinq chapitres.
- Machine virtuelle ou serveur Debian avec accès réseau et SSH, pour l'installation de la pile LAMP et de GLPI.
- Navigateur web pour l'installation et l'utilisation de GLPI.

## 8. Modalités d'évaluation

L'évaluation est formative et s'appuie sur les activités prévues dans le cours :

- questions "Vérifier ses acquis" avec correction, après les chapitres 1, 2 et 3 ;
- exercice d'installation de GLPI : déploiement de la pile LAMP, changement des mots de passe des quatre comptes par défaut et vérification de la disparition du bandeau de sécurité ;
- exercice sur l'instance GLPI : création de trois tickets d'incident, création d'un problème lié avec analyse des 5 pourquoi, demande de changement avec plan de retour arrière, résolution et clôture de l'ensemble, puis rédaction de l'article de base de connaissances correspondant.

## 9. Accessibilité

Le support de cours est fourni en Markdown et consultable hors ligne. Les activités pratiques nécessitent une machine virtuelle Debian et un navigateur web.

## 10. Ressources

- Support de cours : [ITIL : concepts et vocabulaire](01-ITIL-concepts.md), [Le centre de services](02-Le-centre-de-services.md), [ITSM et solutions du marché](03-ITSM-et-solutions.md), [GLPI : installation](04-GLPI-installation.md), [GLPI : utilisation](05-GLPI-utilisation.md)
- Dépôt du cours : <https://github.com/DiginamicAcademy/ITIL-ITSM>
- GLPI, dépôt GitHub : <https://github.com/glpi-project/glpi>
- GLPI, téléchargements : <https://glpi-project.org/downloads/>
- Fiche France Compétences RNCP42463 : <https://www.francecompetences.fr/recherche/rncp/42463/>
- Fiche France Compétences RNCP37680 : <https://www.francecompetences.fr/recherche/rncp/37680/>

## 11. Mise à jour

- Dernière mise à jour du syllabus : 2026-12-04.
- Version du cours documentée : v1.0.2.
- Référentiel RNCP consulté le 2026-12-04 : [RNCP42463](https://www.francecompetences.fr/recherche/rncp/42463/), [RNCP37680](https://www.francecompetences.fr/recherche/rncp/37680/).

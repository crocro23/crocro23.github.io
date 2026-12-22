---
title: "Un mois avec Vibe : cinq usages concrets de l’IA"
date: "2026-12-22"
location: "Mordelles, France"
description: "Bilan d’un mois d’expérimentation avec l’IA : création de site, organisation de dépôts GitHub, tableau de bord, projet entrepreneurial et tri des e-mails"
type: "dev"
tags:
  - "IA"
  - "Vibe coding"
  - "automatisation"
  - "GitHub"
  - "Streamlit"
  - "productivité"
authors:
  - name: "Mickaël Crozon"
    role: "Auteur"
featured: true
---

# Un mois avec Vibe : cinq usages concrets de l’IA

Pendant un mois, j’ai utilisé Vibe pour avancer sur des sujets très différents : présenter mon parcours, remettre de l’ordre dans mes dépôts, construire un outil de pilotage, formaliser une idée d’activité et faire le tri dans mes e-mails.

Ce bilan ne porte pas seulement sur ce que l’IA sait produire. Il montre surtout ce qu’elle peut faire quand on lui fournit le bon contexte, qu’on vérifie ses propositions et qu’on garde la maîtrise des décisions.

## 1. Construire un site à partir de mon parcours

Je lui ai d’abord confié l’adresse de [mon portfolio](https://crocro23.github.io/) et de [mon profil LinkedIn](https://www.linkedin.com/in/mickael-crozon-17a85328/). Ces sources publiques lui ont permis de récupérer des informations sur mon poste et mes articles. Pour aller plus loin, j’ai exporté mes données LinkedIn depuis les paramètres de confidentialité, puis transmis l’archive.

À partir de ces éléments, l’IA a extrait mes cinq postes et leurs résultats chiffrés, mes certifications DataCamp et Anthropic, mes cours, ainsi que mes 267 publications pour alimenter une section « Actualité ». Elle a construit le site section par section ; j’ai relu, validé et corrigé le contenu au fil de l’eau.

Cette expérience m’a rappelé trois choses :

- L’IA ne connaît pas mon parcours et ne peut pas le deviner. C’est à moi de lui fournir la matière, comme un consultant qui interroge son client.
- Le résultat me ressemble parce que les sources viennent de moi et que j’ai validé les choix.
- Elle a aussi fait remonter un contenu que j’avais oublié avoir consulté. J’ai pu le vérifier, juger qu’il n’était pas pertinent et le retirer.

Cette dernière étape correspond à la démarche qualité que je défends : vérifier, questionner, corriger. Comprendre, automatiser, documenter, transmettre : mon portfolio résume bien ce que j’aime dans le métier.

## 2. Harmoniser mes dépôts GitHub

La mise à jour de plusieurs dépôts est le type de tâche répétitive qu’on repousse facilement. Vibe a passé mes dépôts en revue pour améliorer leur présentation et leur cohérence :

- rédiger une description claire pour chaque dépôt ;
- compléter les README avec le but du projet, l’installation et la gestion des secrets ;
- ajouter des topics pour faciliter la découverte des projets sur GitHub ;
- uniformiser les conventions de nommage, avec du PascalCase pour certains projets et du kebab-case pour les autres ;
- repérer et supprimer les dépôts obsolètes.

Le gain principal a été de traiter en une session un ensemble de petites tâches d’entretien, plutôt que de les laisser s’accumuler.

## 3. Créer un tableau de bord avec Streamlit

J’ai également réalisé une [application Streamlit de pilotage des flux CEN-MEN](https://github.com/crocro23/pilotage-CEN-MEN-Streamlit). Elle rassemble six vues : volumes, délais de traitement, analyse P95 des 5 % de plis les plus lents, plis non indexés, taux d’indexation RAD-LAD et erreurs.

L’application propose des filtres croisés sur la période, l’entité, la filière, l’UA, le type de pièce et une recherche plein texte. Les graphiques Plotly sont choisis pour faciliter la lecture : aires par entité, diagrammes circulaires et bulles par filière.

Un point important a été de rendre le taux d’indexation métier fiable : le calcul porte sur la part des plis indexés et a été vérifié à 86 % par comparaison avec un comptage manuel. Le projet est documenté sur GitHub et reproductible en trois commandes.

L’apport le plus visible de l’IA a été la vitesse d’itération. Lorsqu’une formule d’indicateur a été contestée, j’ai pu la recalculer sur le fichier du jour, la comparer au comptage manuel, la corriger et redéployer l’application en quelques minutes. La discussion a ainsi pu se concentrer sur le métier plutôt que sur le code.

## 4. Formaliser un projet pour Ikigai

J’ai consacré un week-end à construire un blueprint pour Ikigai : l’offre, les acheteurs, le prix, les concurrents et un plan d’action détaillé pour les 30 prochains jours.

L’idée est de réduire la ressaisie documentaire dans les cabinets de courtage, les cabinets comptables et les services juridiques, en reliant des workflows d’IA aux outils qu’ils utilisent déjà. Cette piste s’appuie sur mon expérience : aujourd’hui, environ 60 % de mon activité passe par des flux documentaires automatisés, alors qu’elle reposait auparavant sur de la saisie manuelle.

Les ordres de grandeur étudiés donnent une idée de l’enjeu : saisir une facture à la main prendrait 4 à 6 minutes ; une tâche répétitive peut représenter 6 000 à 12 000 € par an et par personne. Le travail de préparation a permis de transformer cette intuition en hypothèses à examiner et en prochaines étapes concrètes.

## 5. Faire le tri dans ma boîte de réception

J’ai demandé à l’IA de résumer mes e-mails, de regrouper les messages par expéditeur ou par sujet, de signaler les urgences et de lister les réponses à envoyer. Elle a analysé les conversations de ma boîte de réception et identifié un seul message réellement urgent, lié à une échéance de connexion Airbnb. Elle a aussi conclu qu’aucun e-mail ne nécessitait de réponse.

Sur les 20 conversations examinées, aucun message ne provenait d’un correspondant réel : il s’agissait de newsletters, de notifications promotionnelles et d’e-mails automatiques sans réponse possible.

Le constat m’a fait réfléchir : ma boîte de réception ressemble parfois davantage à un canal marketing qu’à un outil de communication. Le tri manuel de ces messages est une tâche à faible valeur ajoutée que l’IA peut prendre en charge, à condition de vérifier les urgences et de protéger les informations personnelles.

## Ce que je retiens de ce mois

Ces cinq usages ont un point commun : l’IA a été la plus utile quand elle a accéléré une tâche concrète sans remplacer mon jugement. Elle peut structurer des informations, produire une première version et réduire le temps passé sur des opérations répétitives. Mais le contexte, la vérification des résultats et les arbitrages restent essentiels.

Gagner du temps sur une tâche répétitive, c’est pouvoir le réinvestir dans l’analyse, la qualité et les échanges métier. L’IA ne supprime pas le travail : elle peut déplacer l’effort vers ce qui apporte davantage de valeur.

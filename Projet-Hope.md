# DEVELOPPEMENT FULL STACK AVEC JAVA | S7 2024-25 | PROJET

***

## OBJECTIFS

***

# Créer un Hub des Outils et Plateformes pour les Enseignements [HOPE]

## VOLET FONCTIONNEL

***

Dans chacune des activités pédagogiques (cours, TP, projet…) les enseignants utilisent des outils et/ou plateformes. Afin de faciliter et surtout d'homogénéiser les usages et pratiques, vous êtes sollicités pour remplacer le fichier Excel existant par une application Web (réf le fichier Excel "HOPE_Excel.xlsx" fourni avec les instructions du projet).
Dans le fichier vous trouverez l'ensemble des données disponibles dans le système existant. A minima toutes ces données doivent être intégrées dans la nouvelle application. **Vous pouvez proposer de nouveaux champs si vous le souhaitez.**

**UTILISATEURS/PROFILS**

Trois profils utiliseront votre application :
1. Enseignant
2. Etudiant
3. Administrateur

**FONCTIONNALITÉS ATTENDUES**

1. Ouverture d'une session via un écran de connexion permettant de saisir le login et le mot de passe :
    1. Réaffichage de la même page en cas d'erreur de connexion
    2. Message d'erreur si les informations de connexion ne sont pas valides
    3. Une fois connecté, l'utilisateur verra en haut de chaque page : **Bonjour [Prénom] [NOM]! | Déconnectez-vous**
    4. Un clic sur Déconnectez-vous provoque la fermeture de la session et l'affichage de la page de connexion
2. Une page proposant un affichage synthétique (colonnes A,B,C et E du fichier Excel)
3. En sélectionnant une ligne on peut :
    1. Afficher une page de détails avec -entre autres- les colonnes D, F et G
    2. Supprimer une info existante (admin seulement)
    3. Ajouter un feedback (en nombre limité et à restreindre selon le profil)
    4. Modifier des champs existants (à restreindre selon le profil)
4. Ajout d’une nouvelle information concernant un outil ou une plateforme :
    1. L'administrateur peut ajouter directement.
    2. Les autres profils peuvent proposer des ajouts; à valider ensuite par l'administrateur.
5. Gestion de tous les cas d'erreur potentiels et affichage du message d'erreur approprié dans chaque cas.
6. Implémentez une recherche multicritère (ex. : recherche par domaine, titre, description).

**REMARQUES**

1. Vous pouvez proposer de nouvelles fonctionnalités mais pensez toujours à faire valider votre idée par l'enseignant avant toute mise en oeuvre.
2. Pour le design visuel, vous avez carte blanche. Vous pouvez donc donner libre cours à votre créativité quant au volet UX Design (esthétique, navigation, structure des pages, etc…).

## EXIGENCES TECHNIQUES

1. L'utilisation de Spring Boot est obligatoire.
2. Les stacks de votre application doivent être a minima identiques à celles du TP fil rouge
3. Précisions % la couche (stack) de gestion de la persistance :
    1. Vous pouvez utiliser un autre framework qu'Hibernate, si vous le souhaitez.
    2. Votre modèle de données doit comporter au minimum deux tables, avec des cardinalités du type 1-> n et/ou n-> 1 et/ou voire n -> n.
    3. Créez des requêtes personnalisées du type **_Named Queries_**.
    4. Utilisez les 2 stratégies correspondant aux deux valeurs suivantes de la variable spring.jpa.hibernate.ddl-auto :
        1. update
        2. create-drop
4. Précisions % la couche (stack) de gestion de la vue :
    1. Vous pouvez utiliser la technologie/le framework de votre choix. Vous n'êtes pas obligés d'utiliser Thymeleaf.
    2. Vous pouvez choisir une approche différente du server-side rendering.
    3. L'expérience utilisateur doit être identique quelle que soit la technologie utilisée dans la Vue.
5. Exceptions :
    1. Privilégiez la gestion des erreurs avec **_ResponseStatusException_**.
    2. Créez des exceptions personnalisées.
    3. Gérer les retours de vos services Web avec, notamment, les response codes HTTP.
    4. Capitalisez sur **_ResponseEntity_** pour gérer le retour de vos services RESTful
    5. Ajoutez de la validation de saisies dans vos classes Entity
    6. Assurez un suivi des erreurs et des actions, en ajoutant des logs dans la couche service et dans les gestionnaires d’exceptions ; par exemple dans la couche service avec SLF4J (ou autre librairie de votre choix).
6. Déploiement : déployez votre application pour qu'il soit accessible via une URL sur n'importe quel ordinateur.
7. Documentation :
    1. Dans votre code ajoutez de commentaires qui peuvent aider à comprendre ce que fait un bloc de code ou une instruction. Le nommage devrait être suffisamment intuitif pour éviter une surabondance de commentaires inutiles.
    2. Documenter les API REST avec Swagger ou une autre technologie similaire.



[ALTN72 - LSI - Projet.pdf](https://github.com/user-attachments/files/18148728/ALTN72.-.LSI.-.Projet.pdf)
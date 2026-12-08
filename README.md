# Gestion de stocks en Java

**Projet académique · Java · Programmation orientée objet · Application console**

Une application de gestion commerciale réalisée pour mettre en pratique les classes, les objets, les collections et les interactions en console.

## Fonctionnalités présentes dans le code

- Ajouter et supprimer des articles.
- Ajouter et supprimer des clients.
- Enregistrer et annuler des commandes.
- Afficher les informations des objets gérés.

## Organisation

| Fichier | Rôle |
|---|---|
| `commerciale.java` | Point d’entrée, menu et collections en mémoire |
| `article.java` | Représentation d’un article et de son stock |
| `Client.java` | Représentation d’un client |
| `commande.java` | Représentation d’une commande |
| `ligne.java` | Représentation d’une ligne |
| `personne.java` | Classe de personne |
| `fournisseur.java` | Représentation d’un fournisseur |

## Compilation et lancement

Installer un JDK avec `javac` et `java` accessibles dans le terminal, puis se placer à la racine du dépôt :

```bash
javac -encoding UTF-8 Client.java article.java commande.java commerciale.java fournisseur.java ligne.java personne.java
java commerciale
```

Les noms de fichiers et de classes reprennent le code d’origine et respectent sa casse. Le menu principal permet ensuite de choisir une opération.

## État du projet

Ce dépôt conserve un exercice académique historique. Les données sont stockées dans des collections en mémoire ; aucune persistance en base de données n’est configurée dans l’application principale. La gestion des erreurs et les règles métier peuvent être améliorées.

La mise à jour de présentation ajoute cette documentation sans modifier le code source. L’application n’a pas été réexécutée à cette occasion.

## Auteur

**Divin Mifundu Mabaya** — [Profil et projets principaux](https://github.com/Mifundu).

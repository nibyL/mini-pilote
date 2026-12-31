# CONTRIBUTING – Projet Mini-PILOTE

## 1. Organisation du travail en équipe

Chaque développeur travaille sur une copie locale du projet présente sur son ordinateur.

Le dépôt GitHub constitue le dépôt central de l'équipe. Il permet de partager les modifications et de synchroniser le travail des membres.

## 2. Cycle de travail obligatoire

Avant de commencer à travailler :

```bash
git pull
```

Après avoir effectué ses modifications :

```bash
git add .
git commit -m "Description des modifications"
git push
```

Les autres membres récupèrent ensuite les modifications avec `git pull`.

## 3. Règles de collaboration

- Récupérer les dernières modifications avant de commencer.
- Éviter de modifier simultanément les mêmes fichiers sans concertation.
- Communiquer avant de modifier une classe ou une méthode utilisée par les autres.
- Tester son code avant de le partager.
- Faire des commits réguliers avec des messages explicites.
- Informer les autres membres des modifications importantes.

## 4. Gestion des conflits

Lorsque plusieurs développeurs modifient les mêmes lignes d'un fichier, Git peut signaler un conflit.

Les développeurs concernés doivent examiner les modifications, décider ensemble de la version à conserver et résoudre le conflit avant de finaliser la fusion.

## 5. Objectif

Maintenir un code partagé cohérent, synchronisé et compréhensible par les trois membres du groupe.

## 6. Convention des messages de commit

Les messages de commit doivent être rédigés en anglais et respecter la convention Conventional Commits.

Format :

```text
type: short description
```

Types utilisés :

- `feat` : ajout d'une fonctionnalité.
- `fix` : correction d'une erreur.
- `docs` : modification de la documentation.
- `test` : ajout ou modification de tests.
- `refactor` : réorganisation du code sans modification du comportement.
- `chore` : maintenance et tâches techniques.

Exemples :

```text
docs: add project documentation
feat: implement task management
fix: correct task validation
test: add project service tests
```

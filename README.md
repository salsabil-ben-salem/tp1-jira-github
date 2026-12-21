<div align="center">

# 🔗 TP1 : Jira × GitHub

### Du ticket Jira au site publié sur GitHub Pages

*Chaque tâche Jira est liée à une branche, des commits et une Pull Request GitHub.*

![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)
![PlantUML](https://img.shields.io/badge/PlantUML-diagramme-informational?style=for-the-badge)

🌐 **[Voir le site en ligne](https://salsabil-ben-salem.github.io/tp1-jira-github/)**

</div>

---

## 🎯 Objectif

- Connecter **Jira** et **GitHub** pour suivre une tâche du ticket jusqu'au code.
- Appliquer un **workflow Git** propre : une branche par tâche, des commits clairs, une Pull Request, puis la fusion.
- Publier un site HTML simple avec **GitHub Pages**.
- Documenter l'architecture avec un diagramme **PlantUML**.

---

## 🔄 Workflow Jira → GitHub

```mermaid
flowchart LR
    A[🎫 Ticket Jira<br/>SCRUM-2] --> B[🌿 Branche<br/>SCRUM-2]
    B --> C[💾 Commits<br/>SCRUM-2: ...]
    C --> D[🔀 Pull Request]
    D --> E[✅ Merge dans main]
    E --> F[🌐 GitHub Pages]
```

| Étape | Action |
|---|---|
| 1 | Créer le ticket dans **Jira** (ex. `SCRUM-2`) |
| 2 | Créer une branche portant la clé du ticket |
| 3 | Commiter avec la clé en préfixe : `SCRUM-2: Création de la page groupe` |
| 4 | Ouvrir une **Pull Request**, puis la fusionner dans `main` |
| 5 | Jira affiche automatiquement branches, commits et PR liés au ticket |

> 💡 La clé du ticket (`SCRUM-2`) dans le nom de branche et dans le message de commit permet à Jira de relier le code à la tâche.

---

## 🏗️ Architecture

Le site est statique : le navigateur demande la page, GitHub Pages renvoie `index.html`.

```mermaid
sequenceDiagram
    participant C as 🖥️ Navigateur Web
    participant S as ☁️ Serveur GitHub Pages
    C->>S: Requête HTTP
    S-->>C: Renvoie index.html
```

Diagramme source (PlantUML) : [`docs/architecture.puml`](docs/architecture.puml)

---

## 🗂️ Structure du projet

```
tp1-jira-github/
├── index.html              # Page d'accueil
├── groupe.html             # Page du groupe (ticket SCRUM-2)
├── docs/
│   └── architecture.puml   # Diagramme d'architecture (PlantUML)
└── README.md
```

---

## 🧰 Outils

| Outil | Rôle |
|---|---|
| **Jira** | Gestion des tâches (méthode agile / Scrum) |
| **GitHub** | Hébergement du code, branches et Pull Requests |
| **Git** | Versionnement |
| **HTML** | Pages du site |
| **GitHub Pages** | Hébergement gratuit du site |
| **PlantUML** | Diagramme d'architecture |

---

## 🚀 Consulter le projet

**En ligne :** https://salsabil-ben-salem.github.io/tp1-jira-github/

**En local :**
```bash
git clone https://github.com/salsabil-ben-salem/tp1-jira-github.git
cd tp1-jira-github
```
Puis ouvrir `index.html` dans le navigateur.

---

## 👩‍💻 Auteure

**Salsabil Ben Salem**, étudiante en Génie Logiciel et Systèmes d'Information

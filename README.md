# Focus

<div align="center">
  <img src="public/logo_2.png" alt="Logo Focus" width="140">

  <h3>Votre espace minimaliste pour organiser, travailler et prendre des notes.</h3>

  <p>
    <a href="#-fonctionnalites">Fonctionnalités</a> ·
    <a href="#-aperçu">Aperçu</a> ·
    <a href="#-installation">Installation</a> ·
    <a href="#-développement">Développement</a>
  </p>

  ![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
  ![Electron](https://img.shields.io/badge/Electron-43-47848F?logo=electron&logoColor=white)
  ![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
</div>

**Focus** rassemble trois outils indispensables dans une interface sombre, rapide et sans distraction :

- **Agenda** pour planifier les jours du mois ;
- **Pomodoro** pour rester concentré ;
- **Notes** pour écrire et organiser vos idées avec Markdown.

Disponible comme application web ou application desktop grâce à Electron.

---

## ✨ Fonctionnalités

| Agenda | Pomodoro | Notes |
|:--|:--|:--|
| Calendrier mensuel | Trois modes de session | Organisation par dossiers |
| Rappels colorés | Compteur de pomodoros | Éditeur Markdown |
| Récapitulatif mensuel | Statistiques de concentration | Aperçu en temps réel |
| Sauvegarde locale | Fonds d’écran personnalisables | Guide Markdown intégré |

---

## 🖼️ Aperçu

### Agenda

![Aperçu de l’agenda](.github/assets/agenda_preview.png)

### Pomodoro

<table>
  <tr>
    <td><img src=".github/assets/pomodoro_preview.png" alt="Pomodoro minimaliste"></td>
    <td><img src=".github/assets/pomodoro_prievew2.png" alt="Pomodoro avec arrière-plan"></td>
  </tr>
</table>

### Notes

![Aperçu de l’éditeur Markdown](.github/assets/notes_preview.png)

---

## 🚀 Installation

### Prérequis

- [Node.js](https://nodejs.org/) **20.19+** ou **22.12+**
- [Git](https://git-scm.com/)

### Linux

```bash
git clone https://github.com/Elicopter-Nc/Focus.git
cd Focus
chmod +x install.sh
./install.sh
```

Le script installe les dépendances, construit l’application, crée un raccourci sur le bureau et l’ajoute au menu des applications.

### Windows

```bash
git clone https://github.com/Elicopter-Nc/Focus.git
cd Focus
```

Puis double-cliquez sur `install.bat`.

Le script installe les dépendances, construit l’application Windows et crée un raccourci sur le bureau.

---

## 🛠️ Développement

### Application web

```bash
npm install
npm run dev
```

Ouvrez ensuite [http://localhost:5173](http://localhost:5173).

### Application desktop

```bash
npm install
npm run electron:dev
```

### Construire l’application

```bash
npm run build
```

---

## 📦 Stack technique

| Technologie | Rôle |
|---|---|
| [React 19](https://react.dev/) | Interfaces et composants |
| [Vite 8](https://vite.dev/) | Développement et compilation |
| [Electron 43](https://www.electronjs.org/) | Application desktop |
| [react-markdown](https://github.com/remarkjs/react-markdown) | Rendu Markdown |
| `localStorage` | Sauvegarde locale des données |

---

## 🗂️ Structure du projet

```text
Focus/
├── .github/assets/       # Captures utilisées dans le README
├── public/               # Logos et arrière-plans
├── src/
│   ├── Agenda.jsx        # Calendrier et rappels
│   ├── Pomodoro.jsx      # Minuteur et statistiques
│   ├── Notes.jsx         # Dossiers et éditeur Markdown
│   ├── App.jsx           # Navigation principale
│   └── index.css         # Styles globaux
├── electron.cjs          # Point d’entrée Electron
├── install.sh            # Installation Linux
├── install.bat           # Installation Windows
└── package.json
```

---

## 🎯 Utilisation rapide

1. **Agenda** — ajoutez un rappel depuis un jour du calendrier et choisissez sa couleur.
2. **Pomodoro** — sélectionnez **Pomodoro**, **Short Break** ou **Long Break**, puis démarrez le minuteur.
3. **Notes** — créez un dossier, ajoutez une note et rédigez en Markdown.

---

<div align="center">

Conçu pour rendre les sessions de travail plus claires et plus calmes.

</div>

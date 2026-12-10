# Nootbook

Application web de prise de notes. Elle permet de créer, consulter, modifier et supprimer des notes dans le navigateur. Les notes sont stockées localement : aucune synchronisation entre appareils n'est annoncée.

## Démarrage local

Avec Node.js et npm :

```bash
git clone https://github.com/Nestorservice/nootbook.git
cd nootbook
npm install
npm start
```

Ouvrir l'adresse affichée par le terminal, généralement `http://localhost:3000`. Le manifeste fournit aussi `npm run build` et `npm test`.

## Organisation

- [`src/App.js`](src/App.js) : navigation React Router.
- [`src/components/Home.jsx`](src/components/Home.jsx) : liste des notes.
- [`src/components/Editor.jsx`](src/components/Editor.jsx) : édition.
- [`src/components/ViewNote.jsx`](src/components/ViewNote.jsx) : consultation.
- [`src/components/NotesContext.jsx`](src/components/NotesContext.jsx) : état partagé.

Les données sont propres au stockage du navigateur utilisé. Effacer les données du site efface aussi les notes de ce navigateur.

This page will describe how to start from a bare Next.js application and turn it into a full PWA.

## Starting point

We started from the Polymer 3 landing page.

Create a new branch from master

```bash
git checkout master
git pull
git checkout -b nextjs
```

### Delete all Polymer 3 files

```bash
rm -fr images/ package* polymer.json src test/ index.html
```

You're left with the bare minimum:
```
.
├── .git
├── .gitignore
├── .mergify.yml
├── LICENSE
├── README.md
├── favicon.ico
└── manifest.json
```

* Add `_document.js` page
* Manage the Head in `index.js`
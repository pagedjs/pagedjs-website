---
title: "Migrer depuis le Previewer vers PagedPreview"
subitle: "Un guide pour démarrer avec Paged.js 1.0 alpha"
lang: fr
date: 2026-12-27
draft: false
author: "@fchasen (traduit par @julientaq)"
intro: "Dans Paged.js 1.0 alpha, nous avons remplacé le Previewer par PagedPreview. Un petit tour du propriétaire de comment tout ça fonctionne."

---

Avec la version 1.0 alpha de Paged.js, `PagedPreview` a remplacé `Previewer` en tant que chef d’orchestre. 

Si vous utilisez le Polyfill, tout va bien, vous n’aurez rien à changer. Si vous lancez vous-même la prévisualisation, il y a quelques étapes à mettre à jour. 

`PagePreview` a remplacé les modules du `Previewer` : la préparation des feuilles de styles (on passe du `Polisher` à `PrintStyleSheet`), la gestion du contenu à paginer (au revoir `Chunker` bonjour `Paginator`) et la mise à l’écran des pages à l’écran (en utilisant les composants web `paged-page`).

Le pagedPreview a deux modes, qui acceptent tous les deux les mêmes arguments : 

- `PagedPreview.preview()` présente les pages en groupes à mesure que la mise en page se produit. 
- `PagedPreview.render()` attend que tous les calculs de mise en page soit terminés avant d’afficher toutes les pages d’un coup. 

Les deux méthodes paginent le contenu de la même façon, si ce n’est que `preview` essaie de garder la page réactive alors que `render` va mettre en page le plus vite possible, quitte à saturer la capacité de calcul de la machine (ça sonne plus effrayant que ça n’est réellement, paged.js est plutôt efficace sur cette question). 


## Créer une *preview* 

Comme pour paged.js 0.5, `preview()` spécifie la source, les feuilles de styles et la destination. Seul l’import and le constructeur ont besoin de changer pour `PagedPreview`.


```js
import { PagedPreview } from "pagedjs";

const book = document.querySelector("#book");
const target = document.querySelector("#preview");
const previewer = new PagedPreview();

await previewer.preview(book.content.cloneNode(true), ["book.css"], target);
```

Dans cet exemple le contenu est contenu dans un `<template>`, de manière à ne pas être visible en dehors de la pagination.


```html
<template id="book">
	<h1>Loomings</h1>
	<p>Call me Ishmael.</p>
</template>
<div id="preview"></div>
```

Les pages deviennent visibles en tant qu’enfants du composant web `paged-preview`

```html
<paged-preview id="preview"></paged-preview>
```

Comme pour le 0.5, on peut appeler `previewer.preview()` sans aucun argument pour mettre en page le contenu de `document.body` en utilisant les feuilles de styles appelées par le document.


## Le composant web `<paged-preview>` 

`PagedPreview` est aussi un *web-componant* utilisable directement dans le HTML en plaçant un `<paged-preview>`.

Il paginera automatiquement le contenu ajouté dans un `<template>` enfant, comme ceci : 

```html
<script type="module">
  import "pagedjs";
</script>

<paged-preview>
  <template>
    <article>
      <h1>Chapter One</h1>
      <p>It was a quiet morning.</p>
    </article>
  </template>
</paged-preview>
```

Autre changement important, l’élement `<paged-preview>` déclenche des événements tout au long de la pagination que l’on peut atteindre en utilisant de classiques `addEventListener`: 

- `rendering` - Le process de paginatino a démarré, et l’élément preview exiset.
- `page` - La preview vient d’ajouter une page au document. `event.detail` contient les objets `page`, `fragmentainer`, et `fragment`.
- `pagechange` - Une page a été mise à jour. Dans le cas où une page a été supprimé, `fragmentainer` et `fragment` sont `null`.
- `rendered` - La pagination est terminée et toutes les pages sont visibles.

## Enregistrer un *Handler* (ou un *Hook*) 

Les `hooks` customs dans paged.js alpha sont toujours implémentés par la sous classe `Handler` et leur classes sont enregistrées avec `registerHandlers()`, mais les *callbacks* ne sont plus compatibles avec les nouvelles méthodes de fragmentation.

Les hooks `beforePreview` et `afterPreview` sont les mêmes, toujours asynchrones. Ils sont aussi disponibles avec `PagedConfig` en tant que `before` et `after`. Tous les autres handlers s’exécutent maintenant de manières synchrones pour permettre la manipulation et transformation des CSS, la préparation des sources, les mesurent, les tentatives de *layout*, et le rendu `<paged-page>`.

Nous verrons en détail comment créer des *handlers* dans les articles futurs, mais si votre patience est déjà bien entamée, [la documentation du Fragmentainer catalogue déjà les *hooks* disponibles](https://github.com/pagedjs/fragmentainers/blob/main/docs/handlers.md).


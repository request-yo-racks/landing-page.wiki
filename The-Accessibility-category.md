## The problems

This audit already has a high score, but we can very easily do better. The only problem identified by Lighthouse is:

1. <html> element does not have a [lang] attribute

## Updating the <html> attribute

Again, Next.js [has very good documentation on the subject](https://nextjs.org/docs#custom-document).

Let's create a `./pages/_document.js` file:

```js
```

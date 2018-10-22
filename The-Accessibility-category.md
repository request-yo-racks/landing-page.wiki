## The problems

This audit already has a high score, but we can very easily do better. The only problem identified by Lighthouse is:

1. <html> element does not have a [lang] attribute

## Updating the <html> attribute

Again, Next.js [has very good documentation on the subject](https://nextjs.org/docs#custom-document).

Let's create a `./pages/_document.js` file:

```js
import Document, { Head, Main, NextScript } from 'next/document'

export default class MyDocument extends Document {
    static async getInitialProps(ctx) {
        const initialProps = await Document.getInitialProps(ctx)
        return { ...initialProps }
    }

    render() {
        return (
            <html lang="en">
                <Head>
                    <style>{`
                    * {
                        margin: 0;
                        padding: 0;
                    }
                    html, body {
                        width: 100%;
                        min-height: 100%;
                        font-family: Helvetica, sans-serif;
                    }
                    `}
                    </style>
                </Head>
                <body className="custom_class">
                    <Main />
                    <NextScript />
                </body>
            </html>
        )
    }
}
```
We tweaked the code from the documentation a little bit to set our global CSS selectors.

Restart the dev server, run the Accessibility audit in lighthouse again. We now have a score of 💯!

[:arrow_left: The Best Practices category](https://github.com/request-yo-racks/landing-page/wiki/The-Best-Practices-category) | [:house: PWA](https://github.com/request-yo-racks/landing-page/wiki/To-PWA-and-beyond) | [The SEO category :arrow_right:](https://github.com/request-yo-racks/landing-page/wiki/The-SEO-category)
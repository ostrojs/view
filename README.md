<div align="center">
  <h1>OstroJS Framework</h1>
  
</div>
<br />

<div align="center">
  <h3>OstroJS View</h3>
  <p>View Module for OstroJS</p>
</div>

<br />

<div align="center">

![][javascript-image] [![license-image]][license-url] [![nodejs-image]][npm-url]

</div>

<div align="center">
  <h3>
    <a href="https://ostrojs.com">
      Website
    </a>
   
  </h3>
</div>

 
[javascript-image]: https://img.shields.io/badge/JS-javascript-green
[javascript-url]:  "javascript"

[nodejs-image]: https://img.shields.io/badge/node-%3E%3D%2012.0.0-green
[npm-url]: https://npmjs.org/package/@ostro/view "npm"

[license-image]: https://img.shields.io/github/license/ostrojs/view
[license-url]: LICENSE.md "license"
## Rendering views

Configure an engine in `config/view.ts` and register `ViewServiceProvider` in the application providers. The manager resolves the default engine and lets a controller render a template by its dot-separated view name:

```ts
import ViewServiceProvider from '@ostro/view/viewServiceProvider';

providers: [ViewServiceProvider];

export default class HomeController {
  public async index({ view }: { view: any }) {
    return new Promise((resolve, reject) => {
      view.engine().renderFile('pages.home', { title: 'Welcome' }, (error: unknown, html?: string) => {
        if (error) return reject(error);
        resolve(html);
      });
    });
  }
}
```

The same adapter can share data and helpers for every template:

```ts
const engine = view.engine();
const shared = { appName: 'OstroJS', formatDate: (value: Date) => value.toISOString() };
engine.renderFile('layouts.app', { ...shared, title: 'Dashboard' }, callback);
```

`renderFile` resolves `pages.home` to the configured root and appends the engine extension. The same API works with EJS, Handlebars, Nunjucks, Pug, and Twig adapters.

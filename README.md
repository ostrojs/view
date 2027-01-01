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

## Configuring an engine

`ViewManager` resolves the default engine from `engines.<name>`. The built-in adapters are EJS, Handlebars, Nunjucks, Pug and Twig. Each engine receives a root directory, extension and optional cache setting.

```ts
const views = app.make('view');
const html = await new Promise((resolve, reject) => {
    views.engine('ejs').renderFile('emails/welcome', { name: 'Ada' }, (err, result) => {
        if (err) return reject(err);
        resolve(result);
    });
});
```

`renderFile('emails/welcome', data, callback)` resolves the configured root, converts dots in the name to path separators and appends the configured extension.

## Caching

Set `cache: true` on an engine to cache file contents after the first read. The adapter still delegates template compilation to the selected engine. Disable cache during development when templates change frequently.

## Errors

Requesting an engine without a configuration entry raises `InvalidArgumentException`. A missing template is passed to the callback as the filesystem error, so applications can map it to a 404 or a server error according to their route policy.


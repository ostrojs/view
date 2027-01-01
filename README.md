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

Configure an engine with a root directory, extension, and optional cache. The manager resolves the configured default engine or a named engine:

```ts
const views = app.make('view');
const html = await new Promise((resolve, reject) => {
  views.engine().renderFile('home/index', { user }, (error, result) => {
    if (error) reject(error);
    else resolve(result);
  });
});
```

`renderFile()` resolves dotted names such as `admin.dashboard` below the configured root, appends the engine extension, reads the template, and passes the data object to the adapter. A named engine is useful when an application has more than one template language:

```ts
const adminViews = app.make('view').engine('admin');
adminViews.renderFile('dashboard', { user }, callback);
```

Layouts and shared view data are ordinary template concerns. Put shared values in the data object passed by the controller or service, and keep the template adapter configuration in the application view configuration.

## load ckeditor

Need to include `<script src="//cdn.ckeditor.com/4.5.4/standard/ckeditor.js"></script>` in header of index.html.

To achieve this change `C:\Users\alex\bb\node_modules\hjs-webpack\lib\html-plugin.js` in function `defaultHtml` just before `return`:

```add('<script src="//cdn.ckeditor.com/4.5.4/standard/ckeditor.js"></script>')```

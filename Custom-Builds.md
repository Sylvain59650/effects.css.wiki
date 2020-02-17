# Custom Builds

All effects are in dist/animate.min.css file, you can easily use with 
```javascript
 <link href="effects.css/dist/animate.min.css" rel="stylesheet" type="text/css" />
```

but if you want only few effects, you can use the file which is called as the effect name.

Example 
```javascript
<link href="effects.css/dist/animate-core.min.css" rel="stylesheet" type="text/css" />
 <link href="effects.css/dist/bounceIn.min.css" rel="stylesheet" type="text/css" />
```

Effects.css is powered by [gulp.js](http://gulpjs.com/), which means you can create custom builds pretty easily. First of all, you’ll need Gulp and all other dependencies.


if you want only some of the “attention seekers”, simply edit the `animate-config.json` file to select only the animations you want to use.
Next, run `gulp` to compile your custom builds. 

For example, 

```javascript
"attention_seekers": {
  "bounce": true,
  "flash": false,
  "pulse": false,
  "shake": true,
  "headShake": true,
  "swing": true,
  "tada": true,
  "wobble": true,
  "jello":true
}
```

$> gulp
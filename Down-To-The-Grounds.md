Any experienced programmer will know that jsonHTML in it's current state cannot do everything. Luckily for you, the "Keep it black" philosophy kept me from adding too many abstraction layers, and you can still get down and dirty within jsonHTML. If you use jsonHTML all on its own, you can get pretty far, but there needs to be a way for you to get down deep into your objects and manipulate them. The easiest way to do this, is by adding functions that will be executed after your object is rendered on the DOM. You can add these functions with "helloDiv.addFunction(function() { myFunctionToExecute(); });" You may have noticed, that this property was utilized in the [earlier code example](https://github.com/trillobite/jsonHTML#the-eventful-stuff) under event handling! The bonus with this, is that you are currently still within your jsonHTML object, and can grab its properties directly, before the V8 engine garbege collects it.

I will leave it up to you to figure out what you want to do with this functionality, but here is a basic example to quench your curiosity:

```JavaScript
var helloDiv = $jConstruct('div', {
    text: 'Hello World',
}).addFunction(function() {
    console.log('this was executed after helloDiv was rendered, cool right?!');
});

```

Another limitation with jsonHTML is the fact that the appendHTML function deep inside does not recognize more than the few very basic HTML objects. One solution that I have implemented, which is experimental, but I left just in case I required extended functionality, is the "html" object. You can pass in directly, raw html written by hand as strings, to create HTML objects in which you can manipulate while still within the syntax of jsonHTML.

An untested experimental example of this functionality:
```JavaScript
var helloDiv = $jConstruct('html', {
    data: '<textarea id="helloWorldStuff">Hello World</textarea>', //custom html that will be appeneded to the DOM.
}).addFunction(function() {
    console.log('this is experimental, you should see "Hello World" on the screen though');
});

helloDiv.appendTo('body');
```

If you really want to dig deep into jsonHTML, and mess with it's inner workings, check out the [jsonHTML v0.2 style,](https://github.com/trillobite/jsonHTML#writing-in-a-different-style) you can still write in this style with v0.7+. Basically, your using jsonHTML without touching the $jConstructor, giving you lower level access to everything whenever required.
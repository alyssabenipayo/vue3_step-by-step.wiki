# Vue 3 Absolute Basics

Setting up, we initialize Vue...

```
    <div id="app">
        <p>
            <input type="text" v-model="greeting">
        </p>
        <p>
            {{ greeting }} ({{ greeting.length }})
        </p>
    </div>
```

And then we're mounting it to the page. This means that Vue has access the following element and its children.

```
<div id="app"></div>
```
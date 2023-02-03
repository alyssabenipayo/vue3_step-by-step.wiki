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

Another method called Mounted() will automatically fire when a component mounts to the page. For example, given the example below: 
```
mounted() {
   alert("hello");
}
```
We get the following:

<img width="456" alt="Screen Shot 2023-02-02 at 4 51 25 PM" src="https://user-images.githubusercontent.com/38295612/216484407-05e715fd-952b-4c77-bd27-9c822e6878af.png">

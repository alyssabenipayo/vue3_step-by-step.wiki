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

<img width="881" alt="Screen Shot 2023-02-02 at 4 52 19 PM" src="https://user-images.githubusercontent.com/38295612/216484464-6d75e392-a85a-4c95-8164-a53e04be21ff.png">

# Attribute Binding and Event Handling
When we want to bind the attribute called Class to the result of this expression `buttonClasses: "text-green"`, we use `v-bind:class`.
```
    <div id="app">
        <button v-bind:class="buttonClasses">Click Me</button>
    </div>
    <script>
        Vue.createApp({
            data() {
                return {
                    buttonClasses: "text-green"
                };
            }
        }).mount('#app');
    </script>

```
The short version is to add a colon like so `:class`.
```
    <div id="app">
        <button :class="buttonClasses">Click Me</button>
    </div>
    <script>
        Vue.createApp({
            data() {
                return {
                    buttonClasses: "text-green"
                };
            }
        }).mount('#app');
    </script>

```
The same is true for event handling. Given we have a toggle:
```
    <div id="app">
        <button :class="buttonClasses" v-on:click="toggle">Click Me</button>
    </div>
        
```
The short-cut for `v-on:click` is `@click="toggle"`.
```
    <div id="app">
        <button :class="active ? 'text-red' : 'text-green'" @click="toggle">Click Me</button>
    </div>
        
```
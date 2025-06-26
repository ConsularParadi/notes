---
tags:
  - dev/frontend
status: ongoing
---
#### How to start a svelte project
`npx sv create`
####  Project Structure
- package.json: 

### State

> [!tldr] 
> Used to declare a **reactive, writable value** that holds application state.  
> The value can be **read** and is **updated** (not always) using the returned function.

#### Reactive
Changes the DOM when the declared variable is reassigned.
```ts title:"State"
<script>
const firstName = $state("Default Value");
</script>
```
```html Binding
<input type="text" bind:value={firstName} />
```

- Bind updates the reactive value to the input received.

#### Deeply Reactive
Ensures changes to DOM due to mutability.

> [!tip]
> Deep reactivity is implemented using [proxies](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy), and mutations to the proxy do not affect the original object.

```ts title:"Deep Reactivity"
let numbers = $state([1,2,3,4])
function addNumber() {
	numbers.push(numbers.length + 1);
}
```
```html
<p>Array : {numbers.join(",")}</p>
<button onclick={addNumber}> Add another number </button>
```
#### Derived
Ensure variables computed from [[Svelte#Reactive|reactive]] variables are also re-evaluated whenever their dependencies are updated.
- These are read-only and cannot be manually changed.
```ts title:"Derived Variables"
let fullName = $derived(firstName + " " + lastName);

let total = $derived(
	numbers.reduce((sum, currVal) => {
		return sum + currVal;
	}, 0),
);
```

> [!tip] 
> Anything read **synchronously** inside the `$derived` expression (or `$derived.by` function body) is considered a _dependency_ of the derived state.
###### Update Propagation 
Push-pull system

#### Inspect
Tracking reactive values is cumbersome as they cannot be logged into console.
```ts
console.log(numbers)
// you’ll see a warning, and a message saying the message could not be cloned because numbers is a reactive [proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy).
```
We can either create a non-reactive `snapshot` or use the `$inspect` rune.
```ts title:"Inspecting State"
console.log($state.snapshot(numbers))
// An optional fn can be added to format the output.
$inspect(numbers).with(console.trace)
```
#### Effect
#### Universal Reactivity
Use runes outside components for shared reactivity etc. across components.
```js title:"shared.svelte.js"
export const counter = $state({
	count: 0
});
```
```ts title:"Counter.svelte"
<script>
	import { counter } from './shared.svelte.js';
</script>

<button onclick={() => counter.count += 1}>
	clicks: {counter.count}
</button>
```
```ts title:"+page.svelte"
import Counter from "./Counter.svelte";
```
```html title="+page.svelte"
<Counter />
<Counter />
<Counter />
<!--All 3 counters update simultaneously on one counter's button click.-->
```

> [!caution]
> You cannot export a `$state` declaration from a module if the declaration is reassigned (rather than just mutated), because the importers would have no way to know about it.
### Props
> [!tldr] 
> Used to export variables from a component file or add parameters to a component. 

Short for properties

```ts title:"Component.svelte"
// Can also assign a default value
let {msg="A message from God", init} : {msg: string, init: number} = $props();
let counter = $state({ count: init });
```
```html
<button onclick={increase_count}> {msg} {counter.count} </button>
```
```ts title:"+page.svelte"
import Counter from "./Counter.svelte";
<Counter msg="Push Me" init={10}/>
```
#### Spread Props
Spread contents of a map onto props of a component.
```ts
let counter = {msg: "Yo", init: 21}
```
```html
<Counter {...counter} />
```
Conversely accept a map (destructred or intact) in the component.
```ts
let {...counter} = $props()
let {counter} = $props()
console.log(counter.msg, counter.init)
```


### Logic
#### Conditionals
Renders HTML based on condition/logic.
```html title:"Conditional Example"
{#if count > 10}
	<p>{count} is greater than 10</p>
{:else if count < 5}
	<p>{count} is less than 5</p>
{:else}
	<p>{count} is between 5 and 10</p>
{/if}
```
#### Iteration
For iterating through arrays.

```html title:"Array Iteration"
{#each users as user, index}
<p>{user.id} : {user.name}</p>
{/each}
```

##### Keyed Each Block
#### Await
Await the value of [promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) directly in your markup.
```ts title:"Await"
let greetingPromise = $derived.by(() => {
	const name = firstName;
	return new Promise((resolve, reject) => {
		setTimeout(() => {
			if (name == "Rishi") {
				resolve("Hello Rishi");
			} else {
				reject("Stranger Danger!");
			}
		}, 500);
	});
});
```
```html
{#await greetingPromise}
<p> Getting your first name </p>
{:then greeting} 
{greeting}
{:catch error}
<p style="color: red"> {error} </p>
{/await}
```

> [!note] 
> Notice the use of `const name = firstName` at the start of derived expression. This is done to let `$derived` know that it has to track changes in `firstName` var.
> Otherwise, as the setTimeout function is async, any `$state` variables inside it would not be tracked as dependency.

### Events
#### DOM Events
Can listen to any DOM event on an element (such as click or [pointermove](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointermove_event)) with an `on<name>` function
```ts title:"DOM Event"
<script>
	let m = $state({ x: 0, y: 0 });

	function onpointermove(event) {
		m.x = event.clientX;
		m.y = event.clientY;
	}
</script>
```
```html
<div onpointermove={onpointermove} class="h-screen w-screen">
	<div
		class="absolute bg-blue-500 text-white px-3 py-1 rounded shadow-lg pointer-events-none transition-all duration-75 ease-in-out"
		style="left: {m.x}px; top: {m.y}px"
	>
		{Math.round(m.x)} x {Math.round(m.y)}
	</div>
</div>
```

#### Event Capture
###### Bubbling
Events are triggered from the most innermost elemnt outwards.
##### Capturing
Events are triggered from the most outermost element inwards

#### Event Props
Event handlers can be passed as props to components.
```html title:"App.svelte"
<LoadBalancer increment = {() => value += 10} decrement = {() => value -= 10} />
```
```ts title:"LoadBalancer.svelte"
<script lang="ts">
let { increment, decrement } = $props();
</script>
```
```html
<button onclick={increment}> +1 </button>
<button onclick={decrement}> -1 </button>
```
##### Spread Props
Can also spread the props into a component instead of restructuring.
```ts
let {} = $props();
```
```html
<button onclick={...props}> Click </button>
```
### Bindings
##### Text Inputs
Instead of creating an event handler that updates the value of a variable based on text input, we can bind the variable to the input.
```ts
let name = $state("No name")
```
```html
<input bind:value={name} />
<p> Hello {name} </p>
```
Not only will changes to the value of `name` update the input value, but changes to the input value will update `name`.

##### Numeric Inputs
In the DOM, every input value is a string. That’s unhelpful when you’re dealing with numeric inputs — `type="number"` and `type="range"`
With `bind:value`, Svelte takes care of it for you.
```ts
let a = $state(1);
let b = $state(2);
```
```html
<label>
	<input type="number" value={a} min="0" max="10" />
	<input type="range" value={a} min="0" max="10" />
</label>

<label>
	<input type="number" value={b} min="0" max="10" />
	<input type="range" value={b} min="0" max="10" />
</label>

<p>{a} + {b} = {a + b}</p>
```

##### Checkbox Inputs
Instead of binding to the value, we bind to `checked` attribute of input for checkboxes.
```html
<input type="checkbox" bind:checked={yes} />
```

##### Select Inputs
`bind:value` can be also used with `select` elements.
```html
<select
	bind:value={selected}
	onchange={() => answer = ''}
>
```

##### Group Inputs
For input types such as `checkbox` & `radio`, where multiple inputs are related to a single value, use `bind:group`
```html
<input
	type="radio"
	name="scoops"
	value={number}
	bind:group={scoops}
/>
```

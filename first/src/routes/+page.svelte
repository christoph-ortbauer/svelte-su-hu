<script>
  // one-way bindings
  let count = $state(0);
  let increment = () => count++;
  let message = 'Hello World';

  // two-way bindings
  let name = $state('');

  // conditionals
  let showContents = $state(false);
  let age = $state(0);
</script>

<h2>One-Way Bindings</h2>
<button onclick={increment}>Clicked {count} times</button>
<div>
  <br />
  This is my message: {message}. <br />
  And this is my message as well: {message}. <br />
  This is a property binding:
  <input type="button" value={message.toUpperCase()} />
</div>

<hr />
<h2>Two-Way Bindings</h2>
<div>
  Enter your name: <input bind:value={name} />
  <br />Your name is: {name}
</div>

<hr />
<h2>Conditionals</h2>
<input type="checkbox" bind:checked={showContents} />
{showContents ? 'Hide' : 'Show'} contents
{#if showContents}
  <div>This content can be hidden with the checkbox above</div>
{/if}
<br />
<input type="number" bind:value={age} />
{#if age < 1}
  <span class="error">Age is too low</span>
{:else if age > 99}
  <span class="error">Age is too high</span>
{:else}
  <span class="success">Correct input</span>
{/if}

<style>
  .error {
    color: red;
  }

  .success {
    color: green;
  }
</style>

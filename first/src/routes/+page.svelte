<script>
  // one-way bindings
  let count = $state(0);
  let increment = () => count++;
  let message = 'Hello World';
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

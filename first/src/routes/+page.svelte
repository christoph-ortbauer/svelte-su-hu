<script>
  let numbers = $state([1, 2, 3]);
  let sum = $derived(numbers.reduce((a, n) => a + n, 0));
  let avg = $derived(sum / numbers.length);

  function addNumber() {
    numbers.push(numbers.length + 1);
  }

  function removeNumber() {
    if (numbers.length == 1) return;
    numbers.pop();
  }
</script>

<p>{numbers.join(' + ')} = {sum}</p>
<p>Durchschnitt = {avg}</p>
<button onclick={addNumber}>Add a number</button>
<button onclick={removeNumber}>Remove a number</button>

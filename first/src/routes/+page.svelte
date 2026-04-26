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

  // loops
  const firstnames = ['Christian', 'Beate', 'Andreas', 'Herbert', 'Leonore'];
  const mountains = [
    { name: 'Mount Everest', country: 'Nepal', height: 8848 },
    { name: 'K2', country: 'Pakistan', height: 8611 },
    { name: 'Kangchenjunga', country: 'Nepal', height: 8586 },
    { name: 'Lhotse', country: 'Nepal', height: 8516 },
    { name: 'Makalu', country: 'Nepal', height: 8485 },
  ];

  // text(-area)
  let text = $state('Hello World');

  // combobox
  const countries = [
    { id: 'AT', name: 'Austria' },
    { id: 'CZ', name: 'Czechia' },
    { id: 'SE', name: 'Sweden' },
  ];
  let selectedCountry = $state();

  // checkbox
  let isStudent = $state(false);
  let isAdult = $state(false);
  let hasLicense = $state(false);

  // numberic elements
  let rangeValue = $state('10');
  let numericValue = $state(66);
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

<hr />
<h2>Loops</h2>
<ul>
  {#each firstnames as firstname}
    <li>{firstname.toLocaleLowerCase()}</li>
  {/each}
</ul>
<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Name</th>
      <th>Country</th>
      <th>Height</th>
    </tr>
  </thead>
  <tbody>
    <!-- {#each mountains as mountain, idx} -->
    {#each mountains as { name, country, height }, idx}
      <tr>
        <td>{idx + 1}</td>
        <td>{name}</td>
        <td>{country}</td>
        <td>{height}</td>
      </tr>
    {/each}
  </tbody>
</table>

<hr />
<h2>Text(-area)</h2>
<input bind:value={text} />
<textarea bind:value={text}></textarea>

<hr />
<h2>Combobox</h2>
<select bind:value={selectedCountry}>
  {#each countries as { id, name }}
    <option value={id}>{name}</option>
  {/each}
</select>

<hr />
<h2>Checkbox</h2>
<input type="checkbox" bind:checked={isStudent} /> Student
<input type="checkbox" bind:checked={isAdult} /> Adult
<input type="checkbox" bind:checked={hasLicense} /> License
{#if isStudent && hasLicense}
  <p>This person is a student with a license.</p>
{:else if isAdult}
  <p>This person is an adult.</p>
{/if}

<hr />
<h2>Radio Button</h2>
{#each countries as { id, name }}
  <input type="radio" bind:group={selectedCountry} value={id} /> {name}
{/each}

<hr />
<h2>Listbox</h2>
<select multiple bind:value={selectedCountry}>
  {#each countries as country}
    <option>{country.name}</option>
  {/each}
</select>
Selected country: {selectedCountry}

<hr />
<h2>Numberic elements</h2>
<div>
  <input type="range" bind:value={rangeValue} min="0" max="100" />
  {rangeValue}: {typeof rangeValue}
</div>
<div>
  <input type="number" bind:value={numericValue} min="0" max="100" />
  {numericValue}: {typeof numericValue}
</div>

<style>
  .error {
    color: red;
  }

  .success {
    color: green;
  }

  table {
    border-collapse: collapse;
  }
  th,
  td {
    padding: 8px;
    text-align: left;
  }
  th {
    background-color: #f2f2f2;
  }
</style>

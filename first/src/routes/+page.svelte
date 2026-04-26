<script>
  let entries = $state([
    { descr: 'Buy groceries', finished: false, priority: 2 },
    { descr: 'Walk the dog', finished: true, priority: 3 },
    { descr: 'Finish my homework', finished: false, priority: 1 },
  ]);

  let text = $state('');
  let priority = $state(1);

  function addEntry() {
    if (text.trim() == '') return;
    if (entries.filter((e) => e.descr == text.trim() && !e.finished).length > 0)
      return;
    entries.push({ descr: text, finished: false, priority: priority });
  }

  /**
   * @param {{ descr?: string; finished: boolean; }} entry
   */
  function markAsFinished(entry) {
    entry.finished = true;
  }
</script>

<div id="box">
  <input id="textEntry" bind:value={text} /><br />
  <input id="addButton" onclick={addEntry} type="button" value="Add Item" />
  Priorität: <input type="number" bind:value={priority} min="1" max="3" />

  {#each entries as entry, idx}
    {#if entry.finished}
      <p id="" class="finished">{entry.descr}</p>
    {:else}
      <p
        class="entryRow {entry.priority == 1
          ? 'prio1'
          : entry.priority == 2
            ? 'prio2'
            : 'prio3'}"
      >
        <span>{entry.descr}</span>
        <button class="finishButton" onclick={() => markAsFinished(entry)}
          >Mark as complete</button
        >
      </p>
    {/if}
    <hr />
  {/each}
</div>

<style>
  #box {
    font-family: Arial;
    width: 500px;
    height: 300px auto;
    padding: 25px;
    margin: 0 auto;
    margin-top: 40px;
    box-shadow: 0 4px 70px rgba(0, 0, 0, 0.1);
    border-radius: 30px;
  }

  #textEntry {
    border-radius: 30px;
    padding: 10px;
    width: 60%;
  }

  #addButton {
    background-color: rgb(29, 163, 29);
    color: white;
    cursor: pointer;
    border: 0;
    border-radius: 5px;
    padding: 10px;
    margin-top: 8px;
    margin-bottom: 50px;
  }

  .entryRow {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .finishButton {
    margin-left: auto;
    background-color: rgb(12, 72, 176);
    color: white;
    padding: 7px;
    border-radius: 10px;
  }

  .finished {
    text-decoration: line-through;
    color: grey;
  }

  .prio1 {
    color: red;
  }

  .prio2 {
    color: orange;
  }

  .prio3 {
    color: green;
  }
</style>

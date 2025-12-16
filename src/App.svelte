<script lang="ts">
  import Home from "./pages/Home.svelte";
    import Landing from "./pages/Landing.svelte";
  let currPage = $state(0);
</script>

<main>
  {#if currPage === 0}
    <main>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">
  <h1>Reverse Akinator</h1>
  <h3>Guess your character by asking questions!</h3>
  <button class="btn btn-primary" onclick={()=> currPage =1}>Start Game</button>

</main>
  {:else if currPage === 1}
    <Home />
  {/if}
</main>
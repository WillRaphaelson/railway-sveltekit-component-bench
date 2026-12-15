<script>
  let clicks = $state(0);
</script>
<svelte:head><title>Button · Component Bench</title></svelte:head>
<section class="page">
  <a href="/">← Components</a><h1>Button</h1><p>Click the button to check how it responds.</p>
  <div class="playground">
    <div class="stage"><button type="button" onclick={() => clicks++}>Try the button</button></div>
    <aside aria-label="Demo controls">
      <h2>Interaction</h2><p>Clicks <output aria-live="polite">{clicks}</output></p>
      <button class="reset" type="button" onclick={() => { clicks = 0; }}>Reset counter</button>
    </aside>
  </div>
</section>

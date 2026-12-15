<script>
  import "./site.css";
  let { children } = $props();
</script>
<header class="shell header"><a class="brand" href="/">Component Bench</a><a href="/">Components</a></header>
<main class="shell">{@render children()}</main>

<script>
  import './layout.css';
  import Navbar from '#lib/Navbar.svelte';
  import favicon from '#lib/assets/favicon.svg';

  let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<Navbar />

<main>
  {@render children()}
</main>

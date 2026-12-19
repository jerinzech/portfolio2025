<script>
	import '../app.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>Jerin James | Creative Developer</title>
	<meta name="description" content="Jerin's Creative Developer Portfolio" />
</svelte:head>

{@render children()}

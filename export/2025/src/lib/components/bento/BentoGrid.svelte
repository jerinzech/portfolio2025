<script>
	let { className = '', children } = $props();
</script>

<div
	class="bento-grid mx-auto grid max-w-7xl grid-cols-1 gap-4 md:auto-rows-[18rem] md:grid-cols-3 {className}"
>
	{@render children?.()}
</div>

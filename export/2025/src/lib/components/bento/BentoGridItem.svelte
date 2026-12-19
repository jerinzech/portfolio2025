<script>
	let { className = '', title = '', description = '' } = $props();
</script>

<div
	class="bento-grid-item group/bento row-span-1 flex flex-col justify-between space-y-4 rounded-xl border bg-white p-4 transition duration-200 hover:shadow-xl {className}"
>
	<div class="bento-grid-item-content transition duration-200 group-hover/bento:translate-x-2">
		<div class="bento-grid-item-title mt-2 mb-2 font-sans font-medium">{title}</div>
		<div class="bento-grid-item-description font-sans text-xs font-normal">{description}</div>
	</div>
</div>

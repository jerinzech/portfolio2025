<script>
	let { className = '', title = '', description = '' } = $props();
</script>

<div
	class="group/bento row-span-1 flex flex-col justify-between space-y-4 rounded-xl border bg-white p-4 transition duration-200 hover:shadow-xl {className}"
>
	<div class="transition duration-200 group-hover/bento:translate-x-2">
		<div class="mt-2 mb-2 font-sans font-bold">{title}</div>
		<div class="font-sans text-xs font-normal">{description}</div>
	</div>
</div>

<script>
	let time = $state(null);
	let dateString = $state('');

	$effect(() => {
		const updateClock = () => {
			const now = new Date();
			time = now.toLocaleTimeString('en-GB', { hour12: false });
			dateString = now.toLocaleDateString('en-US', {
				weekday: 'long',
				year: 'numeric',
				month: 'long',
				day: 'numeric'
			});
		};

		updateClock();
		const timerId = setInterval(updateClock, 1000);

		return () => clearInterval(timerId);
	});
</script>

{#if time}
	<footer
		class="flex flex-row items-center justify-center font-['Alexandria'] text-[15px] font-normal tracking-[-0.04em] lg:text-[16px]"
	>
		{dateString}
		<span class="mx-8">|</span>
		{time}
	</footer>
{/if}

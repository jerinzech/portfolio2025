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
		class="site-footer flex flex-row items-center justify-center font-mono text-[13px] font-light tracking-[-0.01em] lg:text-[14px]"
	>
		<span class="site-footer-date">{dateString}</span>
		<span class="site-footer-separator mx-8">|</span>
		<span class="site-footer-time tabular-nums">{time}</span>
	</footer>
{/if}

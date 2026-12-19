<script>
	import Header from '$lib/components/layout/Header.svelte';
	import CFHomepage from '$lib/components/clutterfreeview/CFHomepage.svelte';
	import Footer from '$lib/components/layout/Footer.svelte';
</script>

<div
	class="min-h-screen"
	style="background-image: linear-gradient(rgba(255, 255, 255, 0.05) 1px, transparent 1px), linear-gradient(90deg, rgba(255, 255, 255, 0.05) 1px, transparent 1px); background-size: 17px 17px;"
>
	<div class="homepage-header mx-auto max-h-[10vh] max-w-360">
		<Header />
	</div>

	<div class="homepage-body mx-auto flex min-h-[87vh] max-w-360 flex-col items-center justify-center lg:p-10">
		<CFHomepage />
	</div>

	<div class="homepage-footer mx-auto min-h-[3vh] max-w-360">
		<Footer />
	</div>
</div>

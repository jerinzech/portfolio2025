<script>
	import Header from '$lib/components/layout/Header.svelte';
	import CFHomepage from '$lib/components/clutterfreeview/CFHomepage.svelte';
	import Footer from '$lib/components/layout/Footer.svelte';
	import MeshBackground from '$lib/components/layout/MeshBackground.svelte';
</script>

<div class="homepage-shell relative min-h-screen">
	<MeshBackground />

	<div class="homepage-content relative z-10">
		<div class="homepage-header mx-auto max-h-[10vh] max-w-360">
			<Header />
		</div>

		<main
			class="homepage-body mx-auto flex min-h-[87vh] max-w-360 flex-col items-center justify-center lg:p-10"
		>
			<CFHomepage />
		</main>

		<div class="homepage-footer mx-auto min-h-[3vh] max-w-360">
			<Footer />
		</div>
	</div>
</div>

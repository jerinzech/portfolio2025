<script>
	let container = $state();
	let visible = $state(false);

	const LERP_FACTOR = 0.18;
	const SETTLE_DISTANCE = 0.5;

	let hasTracked = false;
	let targetX = 0;
	let targetY = 0;
	let currentX = 0;
	let currentY = 0;
	let rafId = null;

	function applyPosition(x, y) {
		if (!container) return;
		container.style.setProperty('--mouse-x', `${x}px`);
		container.style.setProperty('--mouse-y', `${y}px`);
	}

	function startSettleLoop() {
		if (rafId !== null) return;

		const step = () => {
			const deltaX = targetX - currentX;
			const deltaY = targetY - currentY;
			currentX += deltaX * LERP_FACTOR;
			currentY += deltaY * LERP_FACTOR;

			if (Math.abs(deltaX) < SETTLE_DISTANCE && Math.abs(deltaY) < SETTLE_DISTANCE) {
				currentX = targetX;
				currentY = targetY;
				applyPosition(currentX, currentY);
				rafId = null;
				return;
			}

			applyPosition(currentX, currentY);
			rafId = requestAnimationFrame(step);
		};

		rafId = requestAnimationFrame(step);
	}

	$effect(() => {
		const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');

		const handlePointerMove = (event) => {
			if (event.pointerType === 'touch') return;

			targetX = event.clientX;
			targetY = event.clientY;

			if (!hasTracked) {
				hasTracked = true;
				currentX = targetX;
				currentY = targetY;
			}

			visible = true;

			if (reducedMotion.matches) {
				currentX = targetX;
				currentY = targetY;
				applyPosition(currentX, currentY);
				return;
			}

			startSettleLoop();
		};

		const handlePointerLeave = () => {
			visible = false;
		};

		const handleBlur = () => {
			visible = false;
		};

		window.addEventListener('pointermove', handlePointerMove, { passive: true });
		window.addEventListener('pointerleave', handlePointerLeave);
		window.addEventListener('blur', handleBlur);

		return () => {
			window.removeEventListener('pointermove', handlePointerMove);
			window.removeEventListener('pointerleave', handlePointerLeave);
			window.removeEventListener('blur', handleBlur);
			if (rafId !== null) {
				cancelAnimationFrame(rafId);
				rafId = null;
			}
		};
	});
</script>

<div
	class="mesh-background fixed inset-0 z-0 pointer-events-none overflow-hidden"
	aria-hidden="true"
	bind:this={container}
>
	<div class="mesh-background-noise"></div>
	<div class="mesh-background-base"></div>
	<div class="mesh-background-glow" style:opacity={visible ? 1 : 0}></div>
	<div class="mesh-background-bloom" style:opacity={visible ? 1 : 0}></div>
</div>

<style>
	.mesh-background {
		/* Parked offscreen until the first pointer event lands. */
		--mouse-x: -1200px;
		--mouse-y: -1200px;
	}

	.mesh-background-base,
	.mesh-background-glow,
	.mesh-background-bloom {
		position: absolute;
		inset: 0;
	}

	.mesh-background-noise {
		position: absolute;
		inset: 0;
		background-image: url('/noiselayer.png');
		background-size: cover;
		background-position: center;
		background-repeat: no-repeat;
		opacity: 0.75;
	}

	.mesh-background-base {
		background-image:
			linear-gradient(rgba(240, 238, 233, 0.055) 1px, transparent 1px),
			linear-gradient(90deg, rgba(240, 238, 233, 0.055) 1px, transparent 1px);
		background-size: var(--mesh-size) var(--mesh-size);
	}

	.mesh-background-glow {
		background-image:
			linear-gradient(rgba(240, 238, 233, 0.58) 1px, transparent 1px),
			linear-gradient(90deg, rgba(240, 238, 233, 0.58) 1px, transparent 1px);
		background-size: var(--mesh-size) var(--mesh-size);
		-webkit-mask-image: radial-gradient(
			circle 100px at var(--mouse-x) var(--mouse-y),
			rgba(0, 0, 0, 1) 0%,
			rgba(0, 0, 0, 0.55) 35%,
			rgba(0, 0, 0, 0.14) 70%,
			transparent 100%
		);
		mask-image: radial-gradient(
			circle 100px at var(--mouse-x) var(--mouse-y),
			rgba(0, 0, 0, 1) 0%,
			rgba(0, 0, 0, 0.55) 35%,
			rgba(0, 0, 0, 0.14) 70%,
			transparent 100%
		);
		opacity: 0;
		transition: opacity 300ms ease-out;
	}

	.mesh-background-bloom {
		background-image:
			linear-gradient(rgba(240, 238, 233, 0.45) 1.5px, transparent 1.5px),
			linear-gradient(90deg, rgba(240, 238, 233, 0.45) 1.5px, transparent 1.5px);
		background-size: var(--mesh-size) var(--mesh-size);
		filter: blur(2.5px);
		-webkit-mask-image: radial-gradient(
			circle 100px at var(--mouse-x) var(--mouse-y),
			rgba(0, 0, 0, 1) 0%,
			rgba(0, 0, 0, 0.55) 35%,
			rgba(0, 0, 0, 0.14) 70%,
			transparent 100%
		);
		mask-image: radial-gradient(
			circle 100px at var(--mouse-x) var(--mouse-y),
			rgba(0, 0, 0, 1) 0%,
			rgba(0, 0, 0, 0.55) 35%,
			rgba(0, 0, 0, 0.14) 70%,
			transparent 100%
		);
		opacity: 0;
		transition: opacity 300ms ease-out;
	}
</style>

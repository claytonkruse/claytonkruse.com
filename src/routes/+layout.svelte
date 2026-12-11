<script>
	import './style.css';

	import Header from '$lib/components/Header';
	import Footer from '$lib/components/Footer';

	/**
	 * @typedef {Object} Props
	 * @property {import('svelte').Snippet} [children]
	 */

	/** @type {Props} */
	let { children } = $props();

	let scrollY = $state(0);

	function updateScrollY() {
		scrollY = Math.round(window.scrollY);
	}

	$effect(() => {
		updateScrollY();
	});
</script>

<svelte:head>
	<link rel="alternate" type="application/rss+xml" title="Clayton Kruse" href="/rss.xml" />
</svelte:head>

<svelte:window onscroll={updateScrollY} />

<div id="parallax" class="h-full" style="--scroll: {scrollY};">
	<div class="parallax-backdrop" aria-hidden="true">
		<div class="parallax-backdrop__pattern parallax-backdrop__pattern--far"></div>
		<div class="parallax-backdrop__pattern parallax-backdrop__pattern--mid"></div>
		<div class="parallax-backdrop__pattern parallax-backdrop__pattern--near"></div>
	</div>

	<div id="base">
		<div id="content" class="flex h-max min-h-full flex-col justify-between">
			<Header />

			<main id="main" class="z-40 m-auto p-7">
				{@render children?.()}
			</main>

			<Footer></Footer>
		</div>
	</div>
</div>

<style>
	#parallax {
		position: relative;
		min-height: 100lvh;
		overflow-x: clip;
		isolation: isolate;
	}

	.parallax-backdrop {
		position: fixed;
		inset: 0;
		z-index: -2;
		overflow: hidden;
		pointer-events: none;
	}

	/* Film grain. */
	.parallax-backdrop::before {
		position: absolute;
		inset: 0;
		z-index: 1;
		content: '';
		background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
		opacity: 0.12;
		mix-blend-mode: overlay;
	}

	/* Vignette: darkens the edges and slightly dims the pattern behind the text. */
	.parallax-backdrop::after {
		position: absolute;
		inset: 0;
		z-index: 2;
		content: '';
		background: radial-gradient(
			ellipse at center,
			rgba(0, 0, 0, 0.15) 30%,
			rgba(0, 0, 0, 0.75) 100%
		);
	}

	/* Each layer sets its own --tile size, --rate of scroll and drift --duration. */
	.parallax-backdrop__pattern {
		position: absolute;
		top: calc(var(--tile) * -1);
		right: 0;
		bottom: calc(var(--tile) * -1);
		left: 0;
		background-image: url(/patterns/fancy-pants.jpg);
		background-repeat: repeat;
		background-size: var(--tile) var(--tile);
		background-position: var(--x, 0px) calc(var(--scroll, 0) * var(--rate) * -1px);
		animation: parallax-pattern-drift var(--duration) linear infinite;
		will-change: transform, background-position;
	}

	.parallax-backdrop__pattern--far {
		--tile: 256px;
		--rate: 0.2;
		--duration: 50s;
	}

	.parallax-backdrop__pattern--mid {
		--tile: 512px;
		--rate: 0.4;
		--duration: 35s;
		--x: 128px;
		opacity: 0.25;
	}

	.parallax-backdrop__pattern--near {
		--tile: 1024px;
		--rate: 0.7;
		--duration: 25s;
		--x: 384px;
		opacity: 0.12;
	}

	@keyframes parallax-pattern-drift {
		from {
			transform: translateY(0);
		}

		to {
			transform: translateY(var(--tile));
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.parallax-backdrop__pattern {
			animation: none;
		}
	}

	#base {
		position: relative;
		min-height: 100%;
	}

	#content {
		position: relative;
		min-height: 100lvh;
	}
</style>

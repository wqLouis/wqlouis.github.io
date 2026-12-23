<script lang="ts">
	import { resolve } from '$app/paths';
	import ReturnButton from '$lib/components/ReturnButton.svelte';
	import { t } from '$lib/i18n';
	import { Spring } from 'svelte/motion';
	import * as m from '$paraglide/messages.js';
	import HeroSection from './components/HeroSection.svelte';
	import FeaturesSection from './components/FeaturesSection.svelte';

	// scroll progress — driven by svelte/motion
	const progress = new Spring(0, { stiffness: 0.12, damping: 0.75 });

	$effect(() => {
		const update = () => {
			const max = document.documentElement.scrollHeight - window.innerHeight;
			progress.set(max > 0 ? Math.min(1, Math.max(0, window.scrollY / max)) : 0);
		};
		update();
		window.addEventListener('scroll', update, { passive: true });
		window.addEventListener('resize', update, { passive: true });
		return () => {
			window.removeEventListener('scroll', update);
			window.removeEventListener('resize', update);
		};
	});
</script>

<svelte:head>
	<title>{t('neotv_hero_title')}</title>
	<meta name="description" content={t('neotv_hero_description')} />
</svelte:head>

<div class="relative min-h-screen w-full bg-bg text-text">
	<div
		class="pointer-events-none fixed top-0 left-0 z-50 h-[3px] rounded-r-full bg-[var(--accent-clay)]"
		style="width: {progress.current * 100}%"
	></div>

	<ReturnButton
		href={resolve('/projects')}
		label={m.krkr_nav_projects()}
		class="absolute top-7 left-6 z-20 md:left-10"
	/>

	<main class="flex w-full flex-col">
		<HeroSection />
		<FeaturesSection />

		<footer class="mt-24 border-t border-border/40 px-6 pt-12 pb-32 md:px-10">
			<div
				class="mx-auto flex w-full max-w-6xl flex-col gap-4 md:flex-row md:items-center md:justify-between"
			>
				<p class="text-xs font-light tracking-wide text-text/70">
					Developed by
					<a
						href="https://github.com/wqLouis"
						class="border-b border-transparent text-text/70 transition-all hover:border-text pointer-coarse:inline-flex pointer-coarse:min-h-11 pointer-coarse:items-center"
						>wqLouis</a
					>
					· {t('neotv_footer_license')}
				</p>
				<p class="max-w-md text-[11px] leading-relaxed font-light tracking-wide text-text/70">
					<span class="tracking-[0.22em] text-text/70 uppercase">
						{t('neotv_features_disclaimer')}
					</span>
					{t('neotv_features_disclaimerText')}
				</p>
			</div>
		</footer>
	</main>
</div>

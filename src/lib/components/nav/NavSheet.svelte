<script lang="ts">
	import { locale, localeLabels, locales, type Locale } from '$lib/stores/locale-store';
	import { theme } from '$lib/stores/theme-store';
	import * as m from '$paraglide/messages.js';
	import { activate, navActions } from './nav-items';
	import { Spring, prefersReducedMotion } from 'svelte/motion';
	import { tick } from 'svelte';

	let { open = false, onclose }: { open?: boolean; onclose: () => void } = $props();

	// @ts-expect-error - paraglide generates exports with special characters
	const t = (key: string) => (m as Record<string, () => string>)[key]?.() ?? key;

	const actions = $derived(navActions(t, $theme, $locale));

	/** the language row opens a short list of the three locales */
	let languagesOpen = $state(false);

	/**
	 * The sheet comes up on a spring: it is pushed from the bottom edge
	 * and it settles, the way a drawer settles and not the way a
	 * transition ends.
	 */
	const reveal = new Spring(0, { stiffness: 0.19, damping: 0.85, precision: 0.001 });

	/** the sheet stays in the document until the spring has come to rest */
	let mounted = $state(false);

	/**
	 * The language row opens on a spring of its own: the three locales
	 * are not cut out of the sheet, they are pushed out of it.
	 */
	const langReveal = new Spring(0, { stiffness: 0.2, damping: 0.85, precision: 0.001 });

	/** the list of locales, measured so the spring knows how far to open */
	let langList = $state<HTMLDivElement | undefined>(undefined);
	let langHeight = $state(0);

	/** the panel itself — focus moves into it while open */
	let dialog = $state<HTMLDivElement | undefined>(undefined);
	let panelEl = $state<HTMLDivElement | undefined>(undefined);

	/* the page beneath the sheet does not scroll while it is open */
	$effect(() => {
		if (!open) return;
		const root = document.documentElement;
		const previous = root.style.overflow;
		root.style.overflow = 'hidden';
		return () => {
			root.style.overflow = previous;
		};
	});

	$effect(() => {
		if (!mounted || !langList) return;
		langHeight = langList.offsetHeight;
	});

	$effect(() => {
		void langReveal.set(
			languagesOpen ? 1 : 0,
			prefersReducedMotion.current ? { instant: true } : {}
		);
	});

	$effect(() => {
		if (open) {
			mounted = true;
			void reveal.set(1, prefersReducedMotion.current ? { instant: true } : {});
			return;
		}
		void reveal.set(0, prefersReducedMotion.current ? { instant: true } : {}).then(() => {
			mounted = false;
		});
	});

	$effect(() => {
		if (!open) {
			languagesOpen = false;
			return;
		}

		// remember where focus came from, then move it into the sheet
		const previous = document.activeElement;
		tick().then(() => {
			if (!open || !dialog) return;
			const first = dialog.querySelector<HTMLElement>('button:not([data-scrim])');
			first?.focus();
		});

		const onKey = (event: KeyboardEvent) => {
			if (event.key === 'Escape') {
				event.preventDefault();
				onclose();
				return;
			}
			if (event.key !== 'Tab' || !dialog) return;
			// a short list: keep tabbing inside the sheet while it is open
			const focusable = Array.from(dialog.querySelectorAll<HTMLElement>('button')).filter(
				(el) => !el.hasAttribute('data-scrim') && !el.closest('[inert]') && el.offsetParent !== null
			);
			if (focusable.length === 0) return;
			const first = focusable[0];
			const last = focusable[focusable.length - 1];
			if (event.shiftKey && document.activeElement === first) {
				event.preventDefault();
				last.focus();
			} else if (!event.shiftKey && document.activeElement === last) {
				event.preventDefault();
				first.focus();
			}
		};
		window.addEventListener('keydown', onKey);
		return () => {
			window.removeEventListener('keydown', onKey);
			if (previous instanceof HTMLElement && previous.isConnected) {
				tick().then(() => previous.focus());
			}
		};
	});

	function selectLocale(newLocale: Locale) {
		locale.set(newLocale);
		onclose();
	}

	function run(action: (typeof actions)[number]) {
		if (action.id === 'lang') {
			languagesOpen = !languagesOpen;
			// on a short screen the locales open below the fold — bring them into view
			if (languagesOpen) {
				setTimeout(
					() => {
						if (!languagesOpen || !panelEl) return;
						if (panelEl.scrollHeight <= panelEl.clientHeight) return;
						panelEl.scrollTo({
							top: panelEl.scrollHeight,
							behavior: prefersReducedMotion.current ? 'auto' : 'smooth'
						});
					},
					prefersReducedMotion.current ? 0 : 520
				);
			}
			return;
		}
		activate(action);
		onclose();
	}
</script>

<!--
	The plain way into the navigation: a sheet with every action on it.
	It opens from a tap on the wheel button and it is the path a keyboard
	or a screen reader takes.
-->
{#if mounted}
	<div
		bind:this={dialog}
		class="fixed inset-0 z-110 flex items-end"
		role="dialog"
		aria-modal="true"
		aria-label={t('common_nav_menu')}
		inert={!open}
		style="padding: calc(0.75rem + env(safe-area-inset-top, 0px)) calc(0.75rem + env(safe-area-inset-right, 0px)) calc(0.75rem + env(safe-area-inset-bottom, 0px)) calc(0.75rem + env(safe-area-inset-left, 0px));"
	>
		<button
			type="button"
			data-scrim
			tabindex="-1"
			class="absolute inset-0 cursor-default touch-none bg-bg/70 backdrop-blur-[2px]"
			style="opacity: {reveal.current}"
			aria-label={t('common_nav_close')}
			onclick={onclose}
		></button>

		<div
			bind:this={panelEl}
			class="relative flex max-h-[calc(100dvh-1.5rem)] w-full flex-col gap-1 overflow-y-auto overscroll-contain rounded-lg border border-border bg-fg p-2 shadow-[0_2px_12px_rgba(0,0,0,0.08)]"
			style="transform: translateY({(1 - reveal.current) *
				72}px); opacity: {reveal.current}; max-height: calc(100dvh - 1.5rem - env(safe-area-inset-top, 0px) - env(safe-area-inset-bottom, 0px));"
		>
			{#each actions as action (action.id)}
				<button
					type="button"
					class="flex min-h-11 w-full cursor-pointer items-center gap-3 rounded-md px-3 py-2 text-left text-sm font-light tracking-wide text-text/80 transition-colors hover:bg-accent/10 active:bg-accent/20"
					onclick={() => run(action)}
				>
					<span class="{action.icon} size-5 shrink-0 text-text/75"></span>
					<span class="flex-1">{action.label}</span>
					{#if action.id === 'lang'}
						<span
							class="icon-[heroicons--chevron-down-20-solid] size-4 shrink-0 text-text/70 transition-transform duration-200 {languagesOpen
								? 'rotate-180'
								: ''}"
						></span>
					{/if}
				</button>

				{#if action.id === 'lang'}
					<!--
						The three locales live in the sheet the whole time; the
						spring decides how much of them the sheet shows.
					-->
					<div
						class="shrink-0 overflow-hidden px-3"
						style="height: {langReveal.current * langHeight}px; opacity: {langReveal.current};"
						inert={!languagesOpen}
					>
						<div bind:this={langList} class="flex flex-col gap-1 pb-1">
							{#each locales as loc (loc)}
								<button
									type="button"
									class="flex min-h-11 cursor-pointer items-center gap-3 rounded-md px-2 py-1.5 text-left text-xs font-light tracking-wider text-text/75 transition-colors hover:bg-accent/10 active:bg-accent/20 {loc ===
									$locale
										? 'text-text'
										: ''}"
									onclick={() => selectLocale(loc)}
								>
									<span class="w-8">{localeLabels[loc]}</span>
									<span class="flex-1">
										{loc === 'en' ? 'English' : loc === 'zh_cn' ? '简体中文' : '繁體中文'}
									</span>
								</button>
							{/each}
						</div>
					</div>
				{/if}
			{/each}
		</div>
	</div>
{/if}

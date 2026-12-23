<script lang="ts">
	import Cityu from '$lib/assets/others/cityu-logo.svg';
	import ProjectGrid from '$lib/components/main/project-grid.svelte';
	import TechGraph from '$lib/components/tech-graph.svelte';
	import * as m from '$paraglide/messages.js';
	import { Spring, prefersReducedMotion } from 'svelte/motion';

	let stage = $state<HTMLDivElement | undefined>();
	let avatarAnchor = $state<HTMLDivElement | undefined>();
	let avatarEl = $state<HTMLDivElement | undefined>();

	// the avatar starts in the middle and then travels to its place
	let avatarLeft = $state('50%');
	let avatarTop = $state('50%');
	let avatarScale = $state(0.82);
	let avatarOpacity = $state(0);

	function centre() {
		if (!stage || !avatarAnchor) return;
		const s = stage.getBoundingClientRect();
		const a = avatarAnchor.getBoundingClientRect();
		avatarTop = `${a.top + a.height / 2 - s.top}px`;
	}

	function land() {
		if (!stage || !avatarAnchor) return;
		const s = stage.getBoundingClientRect();
		const a = avatarAnchor.getBoundingClientRect();
		avatarLeft = `${a.left + a.width / 2 - s.left}px`;
		avatarTop = `${a.top + a.height / 2 - s.top}px`;
		avatarScale = 1;
	}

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

	$effect(() => {
		if (prefersReducedMotion.current) {
			avatarOpacity = 1;
			land();
			return;
		}

		const timers: ReturnType<typeof setTimeout>[] = [];

		// 1 — the avatar shows up in the middle
		timers.push(
			setTimeout(() => {
				centre();
				avatarOpacity = 1;
			}, 80)
		);

		// 2 — it travels to its place and the title flies out of it
		timers.push(setTimeout(() => land(), 620));

		const observer = new ResizeObserver(() => {
			if (avatarScale === 1) land();
		});
		if (avatarAnchor) observer.observe(avatarAnchor);

		return () => {
			timers.forEach(clearTimeout);
			observer.disconnect();
		};
	});
</script>

<div
	class="pointer-events-none fixed top-0 left-0 z-50 h-[3px] rounded-r-full bg-[var(--accent-clay)]"
	style="width: {progress.current * 100}%"
></div>

<main class="flex h-auto w-full flex-col overflow-clip bg-bg pb-32 text-text">
	<section class="mx-auto flex h-screen w-full flex-col" id="home">
		<div bind:this={stage} class="relative mx-auto mt-[42vh] mb-auto flex cursor-default">
			<div class="mx-2 my-auto sm:mx-4">
				<h1
					class="hero-fly hero-fly-right inline-block text-2xl font-light tracking-wider sm:text-3xl"
					style="--d: 780ms"
				>
					{m.main_hero_greeting()}
				</h1>
				<br />
				<span
					class="hero-fly hero-fly-right inline-block text-sm font-light tracking-wide text-text/70"
					style="--d: 900ms">{m.main_hero_tagline()}</span
				>
			</div>
			<!-- the place the avatar travels to — a plain spacer, no outline -->
			<div bind:this={avatarAnchor} class="size-16 shrink-0 sm:size-22"></div>

			<!-- the travelling avatar -->
			<div
				bind:this={avatarEl}
				class="hero-icon pointer-events-none absolute z-10 size-16 overflow-clip rounded-full border border-border sm:size-22"
				style="left: {avatarLeft}; top: {avatarTop}; transform: translate(-50%, -50%) scale({avatarScale}); opacity: {avatarOpacity};"
			>
				<img
					src="https://avatars.githubusercontent.com/u/114333810?v=4"
					alt=""
					class="size-full object-cover"
				/>
			</div>
		</div>
		<button
			class="mx-auto mb-18 flex size-11 cursor-pointer items-center justify-center rounded-sm border border-border transition-all hover:border-text active:border-2 active:border-text"
			onclick={() => {
				document.getElementById('tech-stacks')?.scrollIntoView({
					behavior: prefersReducedMotion.current ? 'auto' : 'smooth'
				});
			}}
			title="To next section"
			aria-label="To next section"
		>
			<span class="icon-[heroicons--arrow-down] size-4 bg-text/70"></span>
		</button>
	</section>

	<section
		class="mx-auto mt-16 flex h-auto min-h-max w-full scroll-mt-8 flex-col px-5 md:mt-24 md:w-[70vw] md:max-w-5xl md:scroll-mt-12 md:px-0"
		id="tech-stacks"
	>
		<div class="mb-8 flex flex-col gap-4 md:mb-10 md:flex-row md:items-end md:justify-between">
			<h2 class="text-2xl font-light tracking-wider">
				{m.main_section_tech_stacks()}
			</h2>
			<div class="h-px w-full bg-border/60 md:mb-3 md:flex-1"></div>
		</div>
		<TechGraph />
	</section>

	<section
		class="mx-auto mt-16 flex w-full scroll-mt-8 flex-col px-5 md:mt-24 md:w-[70vw] md:max-w-5xl md:scroll-mt-12 md:px-0"
		id="edu"
	>
		<div class="mb-8 flex flex-col gap-4 md:mb-10 md:flex-row md:items-end md:justify-between">
			<h2 class="text-2xl font-light tracking-wider">
				{m.main_section_education()}
			</h2>
			<div class="h-px w-full bg-border/60 md:mb-3 md:flex-1"></div>
		</div>
		<div class="relative mx-4 flex flex-col gap-6 md:mx-16">
			<!-- the root of the timeline -->
			<div class="flex w-8 shrink-0 items-center justify-center">
				<div
					class="flex size-16 shrink-0 items-center justify-center rounded-full border border-border bg-bg"
				>
					<img src={Cityu} alt="" class="m-auto h-7" />
				</div>
			</div>

			<!-- the rule starts at the root and runs through the entries -->
			<div class="absolute top-16 bottom-0 left-4 w-px -translate-x-1/2 bg-border"></div>

			<div class="flex">
				<div class="flex w-8 shrink-0 items-center justify-center">
					<div class="relative bg-bg p-1">
						<div class="size-2 rounded-full border border-border bg-bg"></div>
					</div>
				</div>
				<div class="my-auto min-w-0 text-sm font-light tracking-wide">
					<div class="text-base">{m.main_education_ee_title()}</div>
					<div class="text-xs text-text/75">{m.main_education_ee_desc()}</div>
				</div>
			</div>
			<div class="flex">
				<div class="flex w-8 shrink-0 items-center justify-center">
					<div class="relative bg-bg p-1">
						<div class="size-2 rounded-full border border-border bg-bg"></div>
					</div>
				</div>
				<div class="my-auto min-w-0 text-sm font-light tracking-wide">
					<div class="text-base">{m.main_education_cde_title()}</div>
					<div class="text-xs text-text/75">{m.main_education_cde_desc()}</div>
				</div>
			</div>
		</div>
	</section>

	<section
		class="mx-auto mt-16 flex w-full scroll-mt-8 flex-col px-5 md:mt-24 md:w-[70vw] md:max-w-5xl md:scroll-mt-12 md:px-0"
		id="commercial"
	>
		<div class="mb-8 flex flex-col gap-4 md:mb-10 md:flex-row md:items-end md:justify-between">
			<h2 class="text-2xl font-light tracking-wider">
				{m.main_section_commercial()}
			</h2>
			<div class="h-px w-full bg-border/60 md:mb-3 md:flex-1"></div>
		</div>
		<div class="relative mx-4 flex flex-col gap-6 md:mx-16">
			<div class="absolute inset-y-0 left-4 w-px -translate-x-1/2 bg-border"></div>
			<div class="flex">
				<div class="flex w-8 shrink-0 items-center justify-center">
					<div class="relative bg-bg p-1">
						<div class="size-2 rounded-full border border-border bg-bg"></div>
					</div>
				</div>
				<div class="my-auto min-w-0 text-sm font-light tracking-wide">
					<div class="text-base">{m.main_commercial_rightpick_title()}</div>
					<div class="text-xs text-text/75">{m.main_commercial_rightpick_description()}</div>
				</div>
			</div>
			<div class="flex">
				<div class="flex w-8 shrink-0 items-center justify-center">
					<div class="relative bg-bg p-1">
						<div class="size-2 rounded-full border border-border bg-bg"></div>
					</div>
				</div>
				<div class="my-auto min-w-0 text-sm font-light tracking-wide">
					<div class="flex min-w-0 flex-col">
						<div class="text-base">{m.main_commercial_eduai_title()}</div>
						<div class="text-xs text-text/75">{m.main_commercial_eduai_description()}</div>
						<div class="mt-1 text-xs text-text/70 italic">{m.main_commercial_eduai_note()}</div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section
		id="projects"
		class="mx-auto mt-16 flex w-full scroll-mt-8 flex-col px-5 md:mt-24 md:w-[70vw] md:max-w-5xl md:scroll-mt-12 md:px-0"
	>
		<div class="mb-8 flex flex-col gap-4 md:mb-10 md:flex-row md:items-end md:justify-between">
			<h2 class="text-2xl font-light tracking-wider">
				{m.main_section_projects()}
			</h2>
			<div class="h-px w-full bg-border/60 md:mb-3 md:flex-1"></div>
		</div>
		<ProjectGrid />
	</section>

	<section
		id="findme"
		class="mx-auto mt-16 flex w-full scroll-mt-8 flex-col px-5 md:mt-24 md:w-[70vw] md:max-w-5xl md:scroll-mt-12 md:px-0"
	>
		<div class="mx-auto mb-16 text-center">
			<a
				class="my-2 inline-flex min-h-11 items-center gap-2 border-b border-transparent text-sm font-light tracking-wide text-text/75 transition-all hover:border-text"
				title="github"
				href="https://github.com/wqLouis"
				target="_blank"
			>
				<span class="icon-[octicon--mark-github-24] size-5"></span>
				{m.main_github_label()}
			</a>
			<br />
			<a
				class="inline-flex min-h-11 items-center gap-2 border-b border-transparent text-sm font-light tracking-wide text-text/75 transition-all hover:border-text"
				title="mail"
				href="mailto:wql-louis@outlook.com"
			>
				<span class="icon-[tabler--mail] size-5"></span>
				wql-louis@outlook.com
			</a>
		</div>
	</section>

	<span class="mx-5 mb-4 text-center text-xs font-light tracking-wide text-text/70"
		>{m.main_footer_built_with()}</span
	>
</main>

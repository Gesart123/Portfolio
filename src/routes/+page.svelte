<script>
	let projects = [
		{
			id: 1,
			title: 'SEO Optimizer',
			url: 'https://seo-orpin-nu.vercel.app/',
			description: 'Comprehensive SEO optimization platform with modern analytics',
			tags: ['SEO', 'Svelte', 'Tailwind']
		},
		{
			id: 2,
			title: 'CSS Filters',
			url: 'https://aufgabe-css-filters.vercel.app/',
			description: 'Interactive visual effects and CSS filter demonstrations',
			tags: ['CSS', 'Svelte', 'Effects']
		},
		{
			id: 3,
			title: 'Geolocation App',
			url: 'https://geolocation-hazel.vercel.app/',
			description: 'Location-based services with real-time mapping',
			tags: ['API', 'Svelte', 'Maps']
		},
		{
			id: 4,
			title: 'Notification System',
			url: 'https://notification-blue.vercel.app/',
			description: 'Real-time notification management with modern UI',
			tags: ['Svelte', 'Realtime', 'UI']
		},
		{
			id: 5,
			title: 'Restaurant Platform',
			url: 'https://restaurant-theta-topaz.vercel.app/',
			description: 'Full-featured restaurant booking and reservation system',
			tags: ['Svelte', 'Tailwind', 'Database']
		},
		{
			id: 6,
			title: 'Event Manager',
			url: 'https://event-app-rouge.vercel.app/',
			description: 'Advanced event management with calendar integration',
			tags: ['Svelte', 'Events', 'Calendar']
		},
		{
			id: 7,
			title: 'Strandbar',
			url: 'https://strandbar.vercel.app/',
			description: 'Beach bar reservation and booking platform',
			tags: ['Svelte', 'Tailwind', 'Booking']
		}
	];
</script>

<div class="min-h-screen bg-gradient-to-br from-slate-950 via-blue-950 to-slate-900 transition-colors duration-300">
	<!-- Header/Navigation -->
	<header class="sticky top-0 z-50 border-b border-blue-500/20 bg-slate-950/80 backdrop-blur-md">
		<nav class="mx-auto flex max-w-7xl items-center justify-between px-6 py-4 md:px-8">
			<div class="flex items-center gap-3">
				<div class="flex h-10 w-10 items-center justify-center rounded-lg bg-gradient-to-br from-blue-400 to-cyan-400">
					<span class="text-lg font-bold text-slate-950">GM</span>
				</div>
				<span class="hidden text-sm font-semibold text-white md:block">Gesart Mlloja</span>
			</div>
			<a
				href="/contact"
				class="rounded-lg bg-gradient-to-r from-blue-500 to-cyan-500 px-4 py-2 text-sm font-medium text-white transition-all hover:shadow-lg hover:shadow-blue-500/50">
				Contact
			</a>
		</nav>
	</header>

	<!-- Hero Section -->
	<section class="relative overflow-hidden px-6 py-24 md:px-8 md:py-32">
		<!-- Animated Background -->
		<div class="absolute inset-0 -z-10 overflow-hidden">
			<div class="absolute -top-40 -right-40 h-80 w-80 rounded-full bg-blue-500 opacity-20 blur-3xl"></div>
			<div class="absolute -bottom-40 -left-40 h-80 w-80 rounded-full bg-cyan-500 opacity-15 blur-3xl"></div>
		</div>

		<div class="mx-auto max-w-4xl text-center">
			<div class="mb-6 inline-block rounded-full bg-blue-500/20 px-4 py-2 text-sm font-semibold text-blue-300 border border-blue-500/30">
				Welcome to my Portfolio
			</div>

			<h1 class="mb-6 text-5xl font-bold leading-tight text-white md:text-7xl">
				Crafting Digital Experiences
			</h1>

			<p class="mb-8 text-lg text-slate-300 md:text-xl">
				Passionate web developer specializing in modern, responsive applications with Svelte and Tailwind CSS. Turning ideas into elegant, functional solutions.
			</p>

			<div class="flex flex-wrap justify-center gap-4">
				<a
					href="#projects"
					class="inline-flex items-center gap-2 rounded-lg bg-gradient-to-r from-blue-500 to-cyan-500 px-6 py-3 font-semibold text-white transition-all hover:shadow-lg hover:shadow-blue-500/50 active:scale-95"
				>
					View My Work
					<span>→</span>
				</a>
				<a
					href="/contact"
					class="rounded-lg border-2 border-blue-400 px-6 py-3 font-semibold text-blue-300 transition-all hover:bg-blue-500/10 active:scale-95"
				>
					Get in Touch
				</a>
			</div>
		</div>
	</section>

	<!-- Tech Stack Section -->
	<section class="border-y border-blue-500/20 bg-slate-900/50 px-6 py-12 md:px-8">
		<div class="mx-auto max-w-6xl">
			<h3 class="mb-8 text-center text-sm font-semibold uppercase tracking-wide text-blue-400">
				Tech Stack
			</h3>
			<div class="grid grid-cols-3 gap-4 md:grid-cols-7">
				{#each ['Svelte', 'JavaScript', 'Tailwind', 'HTML5', 'CSS3', 'API', 'Git'] as tech}
					<div class="flex items-center justify-center rounded-lg border border-blue-500/30 bg-blue-950/30 px-4 py-3 text-xs font-medium text-blue-300">
						{tech}
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- Projects Section -->
	<section id="projects" class="px-6 py-24 md:px-8">
		<div class="mx-auto max-w-6xl">
			<div class="mb-16">
				<h2 class="mb-3 text-4xl font-bold text-white md:text-5xl">
					Featured Projects
				</h2>
				<p class="text-lg text-slate-400">
					A selection of web applications I've built with modern technologies
				</p>
			</div>

			<div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
				{#each projects as project (project.id)}
					<a
						href={project.url}
						target="_blank"
						rel="noopener noreferrer"
						class="group relative overflow-hidden rounded-2xl border border-blue-500/30 bg-blue-950/30 backdrop-blur transition-all duration-300 hover:border-blue-400/50 hover:shadow-xl hover:shadow-blue-500/20"
					>
						<!-- Gradient Overlay on Hover -->
						<div class="absolute inset-0 bg-gradient-to-br from-blue-500/0 to-cyan-500/0 transition-all duration-300 group-hover:from-blue-500/20 group-hover:to-cyan-500/10"></div>

						<!-- Content -->
						<div class="relative p-6">
							<!-- Title -->
							<h3 class="mb-2 text-xl font-bold text-white">
								{project.title}
							</h3>

							<!-- Description -->
							<p class="mb-6 text-sm text-slate-400">
								{project.description}
							</p>

							<!-- Tags -->
							<div class="mb-6 flex flex-wrap gap-2">
								{#each project.tags as tag}
									<span class="rounded-full bg-blue-500/20 px-3 py-1 text-xs font-medium text-blue-300 border border-blue-500/30">
										{tag}
									</span>
								{/each}
							</div>

							<!-- Link Arrow -->
							<div class="inline-flex items-center gap-2 text-sm font-semibold text-blue-400 transition-all group-hover:gap-3">
								Visit Project
								<span class="inline-block transition-transform group-hover:translate-x-1">→</span>
							</div>
						</div>
					</a>
				{/each}
			</div>
		</div>
	</section>

	<!-- Contact Section -->
	<section class="border-t border-blue-500/20 bg-gradient-to-r from-blue-950/30 to-cyan-950/30 px-6 py-20 md:px-8">
		<div class="mx-auto max-w-2xl text-center">
			<h2 class="mb-4 text-4xl font-bold text-white md:text-5xl">
				Let's Work Together
			</h2>
			<p class="mb-8 text-lg text-slate-300">
				I'm always interested in hearing about new projects and opportunities.
			</p>
			<a
				href="/contact"
				class="inline-flex items-center gap-2 rounded-lg bg-gradient-to-r from-blue-500 to-cyan-500 px-8 py-3 font-semibold text-white transition-all hover:shadow-lg hover:shadow-blue-500/50 active:scale-95"
			>
				Get in Touch
				<span>✉️</span>
			</a>
		</div>
	</section>

	<!-- Footer -->
	<footer class="border-t border-blue-500/20 bg-slate-950/80 px-6 py-8 md:px-8">
		<div class="mx-auto max-w-6xl">
			<div class="mb-6 flex flex-col justify-between gap-4 md:flex-row md:items-center">
				<div>
					<h3 class="font-semibold text-white">Gesart Mlloja</h3>
					<p class="text-sm text-slate-400">Web Developer & Designer</p>
				</div>
				<div class="flex gap-4">
					<a href="https://github.com/Gesart123" target="_blank" class="text-slate-400 transition-colors hover:text-blue-400">
						GitHub
					</a>
					<a href="mailto:gesartmlloja@gmail.com" class="text-slate-400 transition-colors hover:text-blue-400">
						Email
					</a>
				</div>
			</div>
			<div class="border-t border-blue-500/20 pt-6 text-center text-sm text-slate-400">
				<p>© 2026 Gesart Mlloja. All rights reserved.</p>
			</div>
		</div>
	</footer>
</div>

<style>
	:global {
		@tailwind base;
		@tailwind components;
		@tailwind utilities;

		html {
			scroll-behavior: smooth;
		}
	}
</style>

<script>
	let contactMethods = [
		{
			id: 1,
			label: 'Email',
			value: 'gesartmlloja@gmail.com',
			href: 'mailto:gesartmlloja@gmail.com',
			description: 'Send me an email'
		},
		{
			id: 2,
			label: 'Phone',
			value: '+355 67 222 2266',
			href: 'tel:+355672222266',
			description: 'Call me'
		},
		{
			id: 3,
			label: 'GitHub',
			value: 'Gesart123',
			href: 'https://github.com/Gesart123',
			description: 'Check my code'
		},
		{
			id: 4,
			label: 'Instagram',
			value: 'g.m_usr001',
			href: 'https://instagram.com/g.m_usr001',
			description: 'Follow me'
		}
	];

	function copyToClipboard(text) {
		navigator.clipboard.writeText(text);
		alert('Copied: ' + text);
	}
</script>

<div class="min-h-screen bg-gradient-to-br from-slate-950 via-blue-950 to-slate-900">
	<!-- Header -->
	<header class="sticky top-0 z-50 border-b border-blue-500/20 bg-slate-950/80 backdrop-blur-md">
		<nav class="mx-auto flex max-w-7xl items-center justify-between px-6 py-4 md:px-8">
			<a href="/" class="flex items-center gap-3 hover:opacity-80 transition-opacity">
				<div class="flex h-10 w-10 items-center justify-center rounded-lg bg-gradient-to-br from-blue-400 to-cyan-400">
					<span class="text-lg font-bold text-slate-950">GM</span>
				</div>
				<span class="hidden text-sm font-semibold text-white md:block">Gesart Mlloja</span>
			</a>
			<a href="/" class="text-sm font-medium text-slate-400 hover:text-white transition-colors">
				Portfolio
			</a>
		</nav>
	</header>

	<!-- Hero Section -->
	<section class="relative overflow-hidden px-6 py-20 md:px-8 md:py-28">
		<!-- Animated Background -->
		<div class="absolute inset-0 -z-10 overflow-hidden">
			<div class="absolute -top-40 -right-40 h-80 w-80 rounded-full bg-blue-500 opacity-20 blur-3xl"></div>
			<div class="absolute -bottom-40 -left-40 h-80 w-80 rounded-full bg-cyan-500 opacity-15 blur-3xl"></div>
		</div>

		<div class="mx-auto max-w-3xl text-center">
			<div class="mb-6 inline-block rounded-full bg-blue-500/20 px-4 py-2 text-sm font-semibold text-blue-300 border border-blue-500/30">
				Get in Touch
			</div>

			<h1 class="mb-6 text-5xl font-bold leading-tight text-white md:text-6xl">
				Let's Connect
			</h1>

			<p class="mb-8 text-lg text-slate-300 md:text-xl">
				I'm always open to new projects, collaborations, and interesting opportunities. Feel free to reach out!
			</p>
		</div>
	</section>

	<!-- Contact Methods Section -->
	<section class="px-6 py-16 md:px-8">
		<div class="mx-auto max-w-4xl">
			<div class="grid gap-6 md:grid-cols-2">
				{#each contactMethods as method (method.id)}
					<div class="group relative overflow-hidden rounded-2xl border border-blue-500/30 bg-blue-950/30 backdrop-blur transition-all duration-300 hover:border-blue-400/50 hover:shadow-xl hover:shadow-blue-500/20">
						<!-- Gradient Overlay -->
						<div class="absolute inset-0 bg-gradient-to-br from-blue-500/0 to-cyan-500/0 transition-all duration-300 group-hover:from-blue-500/20 group-hover:to-cyan-500/10"></div>

						<!-- Content -->
						<div class="relative p-8">
							<!-- Label -->
							<h3 class="mb-2 text-2xl font-bold text-white">
								{method.label}
							</h3>

							<!-- Description -->
							<p class="mb-4 text-sm text-slate-400">
								{method.description}
							</p>

							<!-- Value -->
							<p class="mb-6 break-all font-mono text-sm font-semibold text-slate-300">
								{method.value}
							</p>

							<!-- Buttons -->
							<div class="flex flex-col gap-3 sm:flex-row">
								<a
									href={method.href}
									target={method.label === 'GitHub' || method.label === 'Instagram' ? '_blank' : undefined}
									rel={method.label === 'GitHub' || method.label === 'Instagram' ? 'noopener noreferrer' : undefined}
									class="flex-1 rounded-lg bg-gradient-to-r from-blue-500 to-cyan-500 px-4 py-2 text-center font-semibold text-white transition-all hover:shadow-lg hover:shadow-blue-500/50 active:scale-95"
								>
									{method.label === 'Email' ? 'Send Email' : method.label === 'Phone' ? 'Call' : 'Visit'}
								</a>
								<button
									onclick={() => copyToClipboard(method.value)}
									class="rounded-lg border-2 border-blue-400 px-4 py-2 font-semibold text-blue-300 transition-all hover:bg-blue-500/10"
								>
									Copy
								</button>
							</div>
						</div>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- Additional Info Section -->
	<section class="border-y border-blue-500/20 bg-slate-900/50 px-6 py-16 md:px-8">
		<div class="mx-auto max-w-3xl">
			<h2 class="mb-8 text-3xl font-bold text-white md:text-4xl">
				Available For
			</h2>

			<div class="grid gap-6 md:grid-cols-2">
				<div class="rounded-lg border border-blue-500/30 bg-blue-950/30 p-6">
					<div class="mb-3 text-3xl">🚀</div>
					<h3 class="mb-2 font-bold text-white">New Projects</h3>
					<p class="text-sm text-slate-400">
						Interested in building something amazing? Let's discuss your project ideas.
					</p>
				</div>

				<div class="rounded-lg border border-blue-500/30 bg-blue-950/30 p-6">
					<div class="mb-3 text-3xl">🤝</div>
					<h3 class="mb-2 font-bold text-white">Collaborations</h3>
					<p class="text-sm text-slate-400">
						Open to collaborating with other developers and designers on exciting projects.
					</p>
				</div>

				<div class="rounded-lg border border-blue-500/30 bg-blue-950/30 p-6">
					<div class="mb-3 text-3xl">💼</div>
					<h3 class="mb-2 font-bold text-white">Freelance Work</h3>
					<p class="text-sm text-slate-400">
						Available for freelance web development projects and consulting.
					</p>
				</div>

				<div class="rounded-lg border border-blue-500/30 bg-blue-950/30 p-6">
					<div class="mb-3 text-3xl">📚</div>
					<h3 class="mb-2 font-bold text-white">Mentoring</h3>
					<p class="text-sm text-slate-400">
						Happy to help others learn web development and best practices.
					</p>
				</div>
			</div>
		</div>
	</section>

	<!-- Response Time Section -->
	<section class="px-6 py-16 md:px-8">
		<div class="mx-auto max-w-3xl">
			<div class="rounded-2xl border-2 border-blue-500/50 bg-gradient-to-r from-blue-950/50 to-cyan-950/50 p-8 text-center">
				<div class="mb-4 text-4xl">⏱️</div>
				<h3 class="mb-2 text-2xl font-bold text-white">Response Time</h3>
				<p class="text-slate-300">
					I typically respond to inquiries within <span class="font-bold text-blue-400">24-48 hours</span>
				</p>
			</div>
		</div>
	</section>

	<!-- CTA Section -->
	<section class="border-t border-blue-500/20 bg-gradient-to-r from-blue-950 to-slate-900 px-6 py-16 md:px-8">
		<div class="mx-auto max-w-3xl text-center">
			<h2 class="mb-4 text-3xl font-bold text-white md:text-4xl">
				Ready to Start Your Project?
			</h2>
			<p class="mb-8 text-lg text-slate-300">
				Reach out to me today and let's bring your ideas to life!
			</p>
			<a
				href="mailto:gesartmlloja@gmail.com"
				class="inline-flex items-center gap-2 rounded-lg bg-gradient-to-r from-blue-500 to-cyan-500 px-8 py-3 font-semibold text-white transition-all hover:shadow-lg hover:shadow-blue-500/50 active:scale-95"
			>
				Send Me an Email
				<span>✉️</span>
			</a>
		</div>
	</section>

	<!-- Footer -->
	<footer class="border-t border-blue-500/20 bg-slate-950/80 px-6 py-8 md:px-8">
		<div class="mx-auto max-w-6xl">
			<div class="text-center text-sm text-slate-400">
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
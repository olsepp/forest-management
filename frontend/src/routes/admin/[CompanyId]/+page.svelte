<script lang="ts">
	import { resolve } from '$app/paths';
	import Icon, { type IconName } from '$lib/components/ui/Icon.svelte';
	import type { CompanyDto } from '$lib/dtos/company/company.dto';

	let { data }: { data: { company: CompanyDto } } = $props();

	type Section = { label: string; description: string; path: string; icon: IconName };

	const sections = $derived.by((): Section[] => {
		if (!data.company) return [];
		const base = `/admin/${data.company.id}`;

		return [
			{
				label: 'Töölaud',
				description: 'Ülevaade kinnistutest ja viimase 30 päeva tegevustest',
				path: `${base}/dashboard`,
				icon: 'dashboard'
			},
			{
				label: 'Kinnistud',
				description: 'Kinnistud, katastriüksused ja eraldised',
				path: `${base}/landproperty`,
				icon: 'map'
			},
			{
				label: 'Tegevused',
				description: 'Logitud tööd, filtreerimine ja Exceli eksport',
				path: `${base}/activity`,
				icon: 'activity'
			},
			{
				label: 'Töökäsud',
				description: 'Töötajatele saadetud ülesanded ja nende staatus',
				path: `${base}/workorder`,
				icon: 'clipboard'
			},
			{
				label: 'Müüdud kinnistud',
				description: 'Varem müüdud kinnistute arhiiv',
				path: `${base}/landproperty-sold`,
				icon: 'archive'
			}
		];
	});
</script>

{#if data.company}
	<div class="space-y-8">
		<header class="flex flex-wrap items-center gap-5">
			<span
				class="grid size-16 shrink-0 place-items-center rounded-2xl bg-forest-700 text-white shadow-card"
			>
				<Icon name="building" size={30} />
			</span>
			<div class="min-w-0">
				<p class="text-xs font-semibold tracking-wider text-forest-600 uppercase">
					Ettevõtte tööruum
				</p>
				<h1 class="mt-1 text-3xl font-bold tracking-tight text-ink">{data.company.name}</h1>
				<!-- propertyCount is not shown: the API currently returns 0 for it -->
				{#if data.company.registrationNumber}
					<p class="mt-1.5 text-sm text-ink-muted tabular-nums">
						Registrikood {data.company.registrationNumber}
					</p>
				{/if}
			</div>
		</header>

		<section>
			<h2 class="ui-section-label">Vali tegevus</h2>
			<ul class="mt-3 grid gap-4 sm:grid-cols-2 xl:grid-cols-3">
				{#each sections as section, i (section.path)}
					<li>
						<a
							href={resolve(section.path as unknown as '/')}
							class="group flex h-full items-start gap-4 rounded-card border border-line bg-surface p-5 shadow-card transition-all duration-150 hover:-translate-y-0.5 hover:border-forest-300 hover:shadow-pop focus-visible:ring-3 focus-visible:ring-forest-500/30 focus-visible:outline-none"
						>
							<span
								class="grid size-11 shrink-0 place-items-center rounded-xl transition-colors {i ===
								0
									? 'bg-forest-700 text-white group-hover:bg-forest-800'
									: 'bg-forest-50 text-forest-700 group-hover:bg-forest-100'}"
							>
								<Icon name={section.icon} size={20} />
							</span>
							<span class="min-w-0 flex-1">
								<span class="flex items-center justify-between gap-2">
									<span class="text-base font-bold text-ink">{section.label}</span>
									<Icon
										name="arrow-right"
										size={17}
										class="text-ink-subtle transition-transform group-hover:translate-x-0.5 group-hover:text-forest-700"
									/>
								</span>
								<span class="mt-1 block text-sm text-ink-muted">{section.description}</span>
							</span>
						</a>
					</li>
				{/each}
			</ul>
		</section>
	</div>
{/if}

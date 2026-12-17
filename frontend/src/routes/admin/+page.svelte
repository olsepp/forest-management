<script lang="ts">
	import { resolve } from '$app/paths';
	import Icon from '$lib/components/ui/Icon.svelte';
	import type { CompanyListDto } from '$lib/dtos/company/company.dto';

	let { data }: { data: { companies: CompanyListDto[] } } = $props();

	let searchQuery = $state('');
	// Only worth showing a search box once the list stops fitting at a glance
	const showSearch = $derived(data.companies.length > 6);

	let filteredCompanies = $derived.by(() => {
		const query = searchQuery.trim().toLowerCase();
		if (!query) return data.companies;
		return data.companies.filter(
			(company) =>
				company.name.toLowerCase().includes(query) ||
				String(company.registrationNumber ?? '').includes(query)
		);
	});
</script>

<div class="space-y-6">
	<header class="flex flex-wrap items-end justify-between gap-4">
		<div>
			<h1 class="text-2xl font-bold tracking-tight text-ink">Vali ettevõte</h1>
			<p class="mt-1 text-sm text-ink-muted">
				Vali ettevõte, mille kinnistuid, tegevusi ja töökäske soovid hallata.
			</p>
		</div>
		{#if showSearch}
			<label class="relative w-72">
				<span class="sr-only">Otsi ettevõtet</span>
				<Icon
					name="search"
					size={16}
					class="pointer-events-none absolute top-1/2 left-3 -translate-y-1/2 text-ink-subtle"
				/>
				<input
					type="search"
					bind:value={searchQuery}
					placeholder="Otsi nime või registrikoodi järgi"
					class="ui-input pl-9"
				/>
			</label>
		{/if}
	</header>

	{#if data.companies.length === 0}
		<div
			class="flex flex-col items-center rounded-card border border-dashed border-line-strong bg-surface px-6 py-16 text-center"
		>
			<span class="grid size-12 place-items-center rounded-full bg-forest-50 text-forest-600">
				<Icon name="building" size={24} />
			</span>
			<p class="mt-4 font-semibold text-ink">Ettevõtteid ei leitud</p>
		</div>
	{:else if filteredCompanies.length === 0}
		<p class="py-10 text-center text-sm text-ink-muted">
			Otsingule vastavaid ettevõtteid ei leitud.
		</p>
	{:else}
		<ul class="grid gap-4 sm:grid-cols-2 xl:grid-cols-3">
			{#each filteredCompanies as company (company.id)}
				<li>
					<a
						href={resolve('/admin/[CompanyId]', { CompanyId: company.id })}
						class="group flex items-center gap-4 rounded-card border border-line bg-surface p-5 shadow-card transition-all duration-150 hover:-translate-y-0.5 hover:border-forest-300 hover:shadow-pop focus-visible:ring-3 focus-visible:ring-forest-500/30 focus-visible:outline-none"
					>
						<span
							class="grid size-12 shrink-0 place-items-center rounded-xl bg-forest-700 text-white transition-colors group-hover:bg-forest-800"
						>
							<Icon name="building" size={22} />
						</span>
						<span class="min-w-0 flex-1">
							<span class="block truncate text-base font-bold text-ink">{company.name}</span>
							{#if company.registrationNumber}
								<span class="mt-0.5 block text-sm text-ink-muted tabular-nums">
									Registrikood {company.registrationNumber}
								</span>
							{/if}
						</span>
						<Icon
							name="arrow-right"
							size={18}
							class="text-ink-subtle transition-transform group-hover:translate-x-0.5 group-hover:text-forest-700"
						/>
					</a>
				</li>
			{/each}
		</ul>
	{/if}
</div>

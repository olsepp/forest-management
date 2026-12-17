<script lang="ts">
	import { page } from '$app/stores';
	import { goto } from '$app/navigation';
	import LandPropertyTable from '$lib/components/admin/LandPropertyTable.svelte';
	import Dropdown from '$lib/components/shared/Dropdown.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';
	import Pagination from '$lib/components/ui/Pagination.svelte';
	import Switch from '$lib/components/ui/Switch.svelte';
	import type { LandPropertyListDto } from '$lib/dtos/land-property/land-property-list.dto';

	let {
		data
	}: {
		data: {
			properties: LandPropertyListDto[];
			total: number;
			skip: number;
			take: number;
			searchText: string;
			county: string;
			isFsc: boolean;
			counties: string[];
		};
	} = $props();

	let searchQuery = $state(data.searchText ?? '');
	let selectedCounty = $state(data.county ?? '');
	let showFscOnly = $state(data.isFsc ?? false);

	const companyId = $derived($page.params.CompanyId ?? '');
	let properties = $derived(data.properties ?? []);
	let total = $derived(data.total ?? 0);
	let skip = $derived(data.skip ?? 0);
	let take = $derived(data.take ?? 20);
	let totalPages = $derived(Math.ceil(total / take));
	let currentPage = $derived(totalPages > 0 ? Math.floor(skip / take) + 1 : 0);

	let countyOptions = $derived([
		{ value: '', label: 'Kõik maakonnad' },
		...(data.counties ?? []).map((county) => ({ value: county, label: county }))
	]);

	// Filters as currently applied (from the URL), as opposed to what is typed but not yet submitted.
	let hasAppliedFilters = $derived(Boolean(data.searchText || data.county || data.isFsc));

	function applyFilters() {
		const url = new URL($page.url);
		url.searchParams.set('skip', '0');
		if (searchQuery.trim()) url.searchParams.set('searchText', searchQuery.trim());
		else url.searchParams.delete('searchText');
		if (selectedCounty) url.searchParams.set('county', selectedCounty);
		else url.searchParams.delete('county');
		if (showFscOnly) url.searchParams.set('isFsc', 'true');
		else url.searchParams.delete('isFsc');
		goto(url.toString(), { replaceState: true });
	}

	function clearAllFilters() {
		searchQuery = '';
		selectedCounty = '';
		showFscOnly = false;
		const url = new URL($page.url);
		url.searchParams.delete('skip');
		url.searchParams.delete('searchText');
		url.searchParams.delete('county');
		url.searchParams.delete('isFsc');
		goto(url.toString(), { replaceState: true });
	}

	function goToPage(p: number) {
		const url = new URL($page.url);
		url.searchParams.set('skip', String((p - 1) * take));
		url.searchParams.set('take', String(take));
		goto(url.toString(), { replaceState: true });
	}
</script>

<div class="space-y-6">
	<header class="flex flex-wrap items-end justify-between gap-4">
		<div>
			<h1 class="text-2xl font-bold tracking-tight text-ink">Kinnistud</h1>
			<p class="mt-1 text-sm text-ink-muted">
				{#if hasAppliedFilters}
					<span class="font-semibold text-ink tabular-nums">{total}</span> kinnistut vastab filtritele
				{:else}
					Kokku <span class="font-semibold text-ink tabular-nums">{total}</span> kinnistut
				{/if}
			</p>
		</div>
	</header>

	{#if data.properties.length === 0 && total === 0 && !hasAppliedFilters}
		<div
			class="flex flex-col items-center rounded-card border border-dashed border-line-strong bg-surface px-6 py-16 text-center"
		>
			<span class="grid size-12 place-items-center rounded-full bg-forest-50 text-forest-600">
				<Icon name="tree" size={24} />
			</span>
			<p class="mt-4 font-semibold text-ink">Kinnistuid pole veel lisatud</p>
			<p class="mt-1 text-sm text-ink-muted">Selle ettevõtte jaoks kinnistuid ei leitud.</p>
		</div>
	{:else}
		<section class="overflow-visible rounded-card border border-line bg-surface shadow-card">
			<!-- Toolbar -->
			<div class="flex flex-wrap items-center gap-3 border-b border-line p-4">
				<label class="relative min-w-64 flex-1">
					<span class="sr-only">Otsi kinnistuid</span>
					<Icon
						name="search"
						size={16}
						class="pointer-events-none absolute top-1/2 left-3 -translate-y-1/2 text-ink-subtle"
					/>
					<input
						type="search"
						bind:value={searchQuery}
						onkeydown={(e) => {
							if (e.key === 'Enter') applyFilters();
						}}
						placeholder="Otsi nime, registrinumbri või katastrinumbri järgi"
						class="h-10 w-full rounded-control border border-line-strong bg-surface pr-3 pl-9 text-sm text-ink shadow-sm placeholder:text-ink-subtle focus:border-forest-500 focus:ring-3 focus:ring-forest-500/20 focus:outline-none"
					/>
				</label>

				<div class="w-52">
					<span class="sr-only">Filtreeri maakonna järgi</span>
					<Dropdown
						bind:value={
							() => selectedCounty,
							(county) => {
								selectedCounty = county;
								applyFilters();
							}
						}
						options={countyOptions}
						placeholder="Kõik maakonnad"
					/>
				</div>

				<Switch bind:checked={showFscOnly} onchange={applyFilters}>Ainult FSC</Switch>

				<Button variant="primary" onclick={applyFilters}>
					<Icon name="search" size={16} />
					Otsi
				</Button>
			</div>

			<!-- Applied filters -->
			{#if hasAppliedFilters}
				<div
					class="flex flex-wrap items-center gap-2 border-b border-line bg-surface-muted px-4 py-2.5"
				>
					<span class="text-xs font-medium text-ink-muted">Filtrid:</span>
					{#if data.searchText}
						<button
							type="button"
							class="filter-chip"
							onclick={() => {
								searchQuery = '';
								applyFilters();
							}}
							aria-label="Eemalda otsingufilter"
						>
							„{data.searchText}”
							<Icon name="x" size={12} strokeWidth={2.5} />
						</button>
					{/if}
					{#if data.county}
						<button
							type="button"
							class="filter-chip"
							onclick={() => {
								selectedCounty = '';
								applyFilters();
							}}
							aria-label="Eemalda maakonnafilter"
						>
							{data.county}
							<Icon name="x" size={12} strokeWidth={2.5} />
						</button>
					{/if}
					{#if data.isFsc}
						<button
							type="button"
							class="filter-chip"
							onclick={() => {
								showFscOnly = false;
								applyFilters();
							}}
							aria-label="Eemalda FSC filter"
						>
							Ainult FSC
							<Icon name="x" size={12} strokeWidth={2.5} />
						</button>
					{/if}
					<button
						type="button"
						class="ml-1 text-xs font-semibold text-danger-600 hover:underline"
						onclick={clearAllFilters}
					>
						Tühjenda filtrid
					</button>
				</div>
			{/if}

			{#if data.properties.length === 0}
				<div class="flex flex-col items-center px-6 py-14 text-center">
					<span
						class="grid size-11 place-items-center rounded-full bg-surface-muted text-ink-subtle"
					>
						<Icon name="search" size={20} />
					</span>
					<p class="mt-3 font-semibold text-ink">Tulemusi ei leitud</p>
					<p class="mt-1 text-sm text-ink-muted">
						Praegusele otsingule vastavaid kinnistuid ei leitud.
					</p>
					<Button size="sm" class="mt-4" onclick={clearAllFilters}>Tühjenda filtrid</Button>
				</div>
			{:else}
				<LandPropertyTable {properties} {companyId} />

				{#if total > 0}
					<div
						class="flex flex-wrap items-center justify-between gap-3 border-t border-line px-4 py-3"
					>
						<p class="text-[0.8125rem] text-ink-muted tabular-nums">
							Näitan <span class="font-semibold text-ink"
								>{skip + 1}–{Math.min(skip + take, total)}</span
							>
							/ {total}
						</p>
						{#if totalPages > 1}
							<Pagination {currentPage} {totalPages} onPageChange={goToPage} />
						{/if}
					</div>
				{/if}
			{/if}
		</section>
	{/if}
</div>

<style>
	.filter-chip {
		display: inline-flex;
		align-items: center;
		gap: 0.375rem;
		border-radius: 9999px;
		background: var(--surface);
		padding: 0.25rem 0.625rem;
		font-size: 0.75rem;
		font-weight: 600;
		color: var(--forest-800);
		box-shadow: inset 0 0 0 1px var(--forest-200);
		transition: background-color 0.15s ease;
	}

	.filter-chip:hover {
		background: var(--forest-50);
	}
</style>

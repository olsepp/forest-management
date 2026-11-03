<script lang="ts">
	import { page } from '$app/stores';
	import LandPropertyTable, {
		tableCadasters
	} from '$lib/components/admin/LandPropertyTable.svelte';
	import Dropdown from '$lib/components/shared/Dropdown.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';
	import type { LandPropertyListDto } from '$lib/dtos/land-property/land-property-list.dto';

	let { data }: { data: { properties: LandPropertyListDto[] } } = $props();

	let searchQuery = $state('');
	let selectedCounty = $state('');
	const companyId = $derived($page.params.CompanyId ?? '');
	let properties = $derived(data.properties);
	let normalizedSearchQuery = $derived(searchQuery.trim().toLowerCase());
	let availableCounties = $derived.by(() => {
		const counties = properties
			.map((property) => property.county?.trim())
			.filter((county): county is string => Boolean(county));

		return [...new Set(counties)].sort((a, b) => a.localeCompare(b));
	});
	let countyOptions = $derived([
		{ value: '', label: 'Kõik maakonnad' },
		...availableCounties.map((county) => ({ value: county, label: county }))
	]);
	let filteredProperties = $derived.by(() => {
		return properties.filter((property) => {
			const matchesSearch =
				!normalizedSearchQuery || propertyMatchesSearch(property, normalizedSearchQuery);
			const matchesCounty = !selectedCounty || property.county === selectedCounty;

			return matchesSearch && matchesCounty;
		});
	});
	let hasFilters = $derived(Boolean(normalizedSearchQuery || selectedCounty));

	function propertySearchableCadastralNumbers(property: LandPropertyListDto): string[] {
		const fromTableMap = tableCadasters(property).map((item) => item.cadastralNumber);
		const fromListDto = Array.isArray(property.cadastralNumbers) ? property.cadastralNumbers : [];

		return [...new Set([...fromTableMap, ...fromListDto])];
	}

	function propertyMatchesSearch(property: LandPropertyListDto, query: string): boolean {
		if (!query) return true;

		const propertyName = property.name?.toLowerCase() ?? '';
		const registrationNumber = String(property.registrationNumber ?? '').toLowerCase();
		const cadastralNumbers = propertySearchableCadastralNumbers(property);

		if (propertyName.includes(query)) return true;
		if (registrationNumber.includes(query)) return true;

		return cadastralNumbers.some((number) => number.toLowerCase().includes(query));
	}

	function clearFilters() {
		searchQuery = '';
		selectedCounty = '';
	}
</script>

<div class="space-y-6">
	<header>
		<h1 class="text-2xl font-bold tracking-tight text-ink">Müüdud kinnistud</h1>
		<p class="mt-1 text-sm text-ink-muted">
			{#if hasFilters}
				<span class="font-semibold text-ink tabular-nums">{filteredProperties.length}</span> / {properties.length}
				müüdud kinnistut vastab filtritele
			{:else}
				Kokku <span class="font-semibold text-ink tabular-nums">{properties.length}</span> müüdud kinnistut
			{/if}
		</p>
	</header>

	{#if data.properties.length === 0}
		<div
			class="flex flex-col items-center rounded-card border border-dashed border-line-strong bg-surface px-6 py-16 text-center"
		>
			<span class="grid size-12 place-items-center rounded-full bg-amber-50 text-amber-700">
				<Icon name="archive" size={24} />
			</span>
			<p class="mt-4 font-semibold text-ink">Müüdud kinnistuid pole</p>
			<p class="mt-1 text-sm text-ink-muted">Müüdud kinnistuid ei leitud.</p>
		</div>
	{:else}
		<section class="ui-card overflow-visible!">
			<div class="flex flex-wrap items-center gap-3 border-b border-line p-4">
				<label class="relative min-w-64 flex-1">
					<span class="sr-only">Otsi müüdud kinnistuid</span>
					<Icon
						name="search"
						size={16}
						class="pointer-events-none absolute top-1/2 left-3 -translate-y-1/2 text-ink-subtle"
					/>
					<input
						type="search"
						bind:value={searchQuery}
						placeholder="Otsi nime, registrinumbri või katastrinumbri järgi"
						class="ui-input pl-9"
					/>
				</label>

				<div class="w-52">
					<span class="sr-only">Filtreeri maakonna järgi</span>
					<Dropdown
						bind:value={selectedCounty}
						options={countyOptions}
						placeholder="Kõik maakonnad"
					/>
				</div>

				{#if hasFilters}
					<Button variant="ghost" onclick={clearFilters}>
						<Icon name="x" size={15} />
						Tühjenda filtrid
					</Button>
				{/if}
			</div>

			{#if filteredProperties.length === 0}
				<div class="flex flex-col items-center px-6 py-14 text-center">
					<span
						class="grid size-11 place-items-center rounded-full bg-surface-muted text-ink-subtle"
					>
						<Icon name="search" size={20} />
					</span>
					<p class="mt-3 font-semibold text-ink">Tulemusi ei leitud</p>
					<p class="mt-1 text-sm text-ink-muted">
						Praegusele otsingule vastavaid müüdud kinnistuid ei leitud.
					</p>
					<Button size="sm" class="mt-4" onclick={clearFilters}>Tühjenda filtrid</Button>
				</div>
			{:else}
				<LandPropertyTable properties={filteredProperties} {companyId} />
				<div class="border-t border-line px-4 py-3">
					<p class="text-[0.8125rem] text-ink-muted tabular-nums">
						Näitan <span class="font-semibold text-ink">{filteredProperties.length}</span> / {properties.length}
					</p>
				</div>
			{/if}
		</section>
	{/if}
</div>

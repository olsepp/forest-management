<script lang="ts">
	import { resolve } from '$app/paths';
	import FscBadge from '$lib/components/shared/FscBadge.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';

	// Breadcrumb, title and "where is this logged" strip for the admin "Logi tegevus" pages.
	let {
		companyId,
		landProperty,
		cadaster,
		forestStand = null
	}: {
		companyId: string;
		landProperty: { id: string; name: string; isFsc?: boolean };
		cadaster: { id: string; cadastralNumber: string };
		forestStand?: { id: string; number: number } | null;
	} = $props();
</script>

<div>
	<nav class="flex flex-wrap items-center gap-1.5 text-sm text-ink-muted" aria-label="Asukoht">
		<a
			class="font-medium transition-colors hover:text-forest-700"
			href={resolve('/admin/[CompanyId]/landproperty', { CompanyId: companyId })}>Kinnistud</a
		>
		<Icon name="chevron-right" size={14} class="text-ink-subtle" />
		<a
			class="font-medium transition-colors hover:text-forest-700"
			href={resolve('/admin/[CompanyId]/landproperty/[LandPropertyId]', {
				CompanyId: companyId,
				LandPropertyId: landProperty.id
			})}>{landProperty.name}</a
		>
		<Icon name="chevron-right" size={14} class="text-ink-subtle" />
		<a
			class="font-medium tabular-nums transition-colors hover:text-forest-700"
			href={resolve('/admin/[CompanyId]/cadaster/[CadasterId]', {
				CompanyId: companyId,
				CadasterId: cadaster.id
			})}>{cadaster.cadastralNumber}</a
		>
		{#if forestStand}
			<Icon name="chevron-right" size={14} class="text-ink-subtle" />
			<a
				class="font-medium transition-colors hover:text-forest-700"
				href={resolve('/admin/[CompanyId]/foreststand/[ForestStandId]', {
					CompanyId: companyId,
					ForestStandId: forestStand.id
				})}>Eraldis {forestStand.number}</a
			>
		{/if}
		<Icon name="chevron-right" size={14} class="text-ink-subtle" />
		<span class="text-ink">Logi tegevus</span>
	</nav>

	<h1 class="mt-3 text-2xl font-bold tracking-tight text-ink">
		Logi tegevus {forestStand ? 'eraldisele' : 'katastrile'}
	</h1>

	<dl
		class="mt-4 flex flex-wrap divide-x divide-line overflow-hidden rounded-card border border-line bg-surface shadow-card"
	>
		<div class="flex min-w-0 flex-1 items-center gap-3 px-4 py-3">
			<span class="grid size-8 shrink-0 place-items-center rounded-lg bg-forest-50 text-forest-600">
				<Icon name="map" size={15} />
			</span>
			<div class="min-w-0">
				<dt class="ui-dt">Kinnistu</dt>
				<dd class="mt-0.5 flex items-center gap-2 text-sm font-semibold">
					<a
						class="truncate text-forest-700 hover:underline"
						href={resolve('/admin/[CompanyId]/landproperty/[LandPropertyId]', {
							CompanyId: companyId,
							LandPropertyId: landProperty.id
						})}>{landProperty.name}</a
					>
					<FscBadge isFsc={landProperty.isFsc} />
				</dd>
			</div>
		</div>
		<div class="flex min-w-0 flex-1 items-center gap-3 px-4 py-3">
			<span class="grid size-8 shrink-0 place-items-center rounded-lg bg-forest-50 text-forest-600">
				<Icon name="dashboard" size={15} />
			</span>
			<div class="min-w-0">
				<dt class="ui-dt">Kataster</dt>
				<dd class="mt-0.5 text-sm font-semibold tabular-nums">
					<a
						class="text-forest-700 hover:underline"
						href={resolve('/admin/[CompanyId]/cadaster/[CadasterId]', {
							CompanyId: companyId,
							CadasterId: cadaster.id
						})}>{cadaster.cadastralNumber}</a
					>
				</dd>
			</div>
		</div>
		<div class="flex min-w-0 flex-1 items-center gap-3 px-4 py-3">
			<span class="grid size-8 shrink-0 place-items-center rounded-lg bg-forest-50 text-forest-600">
				<Icon name="tree" size={15} />
			</span>
			<div class="min-w-0">
				<dt class="ui-dt">Eraldis</dt>
				<dd class="mt-0.5 text-sm font-semibold">
					{#if forestStand}
						<a
							class="text-forest-700 hover:underline"
							href={resolve('/admin/[CompanyId]/foreststand/[ForestStandId]', {
								CompanyId: companyId,
								ForestStandId: forestStand.id
							})}>Eraldis {forestStand.number}</a
						>
					{:else}
						<span class="text-ink-muted">Kogu kataster</span>
					{/if}
				</dd>
			</div>
		</div>
	</dl>
</div>

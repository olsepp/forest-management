<script lang="ts">
	import { page } from '$app/stores';
	import { resolve } from '$app/paths';
	import { cadasterService } from '$lib/services/cadaster';
	import CadastralMap from '$lib/components/shared/CadastralMap.svelte';
	import FscBadge from '$lib/components/shared/FscBadge.svelte';
	import WorkOrderModal from '$lib/components/admin/WorkOrderModal.svelte';
	import Badge from '$lib/components/ui/Badge.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';
	import type {
		ForestStandListDto,
		CadasterDto,
		CadasterUpdateDto,
		ActivityListDto
	} from '$lib/dtos/cadaster/cadaster.dto';
	import { formatUserName } from '$lib/utils/format-user';

	let {
		data
	}: {
		data: {
			cadaster: CadasterDto | null;
			forestStands: ForestStandListDto[];
			activities: ActivityListDto[];
		};
	} = $props();

	let cadaster = $derived(data.cadaster);
	let forestStands = $derived(sortForestStandsByNumber(data.forestStands ?? []));
	let activities = $derived(data.activities ?? []);
	let isLoading = $derived(!cadaster);
	let isSaving = $state(false);
	let isEditMode = $state(false);
	let showWorkOrderModal = $state(false);
	let errorMessage = $state('');
	let successMessage = $state('');
	const companyId = $derived($page.params.CompanyId ?? '');

	let form = $state({
		cadastralNumber: '',
		forestArea: '',
		arableArea: '',
		grasslandArea: '',
		yardArea: '',
		buildingFootprintArea: '',
		underwaterArea: '',
		otherArea: '',
		soilQualityIndex: '',
		calculatedVolume: '',
		volumeGrowth: ''
	});

	function toStringNumber(value: number | null | undefined): string {
		if (typeof value !== 'number' || Number.isNaN(value)) return '';
		return String(value);
	}

	function parseNumber(value: string): number {
		const parsed = Number(value);
		return Number.isFinite(parsed) ? parsed : 0;
	}

	function sortForestStandsByNumber(items: ForestStandListDto[]): ForestStandListDto[] {
		return [...items].sort((a, b) => a.number - b.number);
	}

	function formatDateTime(value: string): string {
		const date = new Date(value);
		if (Number.isNaN(date.getTime())) return '—';
		return date.toLocaleString();
	}

	function formatActivityQuantity(item: ActivityListDto): string {
		const quantity =
			typeof item.quantity === 'number' && Number.isFinite(item.quantity) ? item.quantity : 0;
		return item.unit ? `${quantity} ${item.unit}` : String(quantity);
	}

	function forestStandLabel(item: ActivityListDto): string {
		if (
			typeof item.forestStandNumber === 'number' &&
			Number.isFinite(item.forestStandNumber) &&
			item.forestStandNumber > 0
		) {
			return String(item.forestStandNumber);
		}
		return '—';
	}

	function fillForm(detail: CadasterDto): void {
		form = {
			cadastralNumber: detail.cadastralNumber ?? '',
			forestArea: toStringNumber(detail.forestArea),
			arableArea: toStringNumber(detail.arableArea),
			grasslandArea: toStringNumber(detail.grasslandArea),
			yardArea: toStringNumber(detail.yardArea),
			buildingFootprintArea: toStringNumber(detail.buildingFootprintArea),
			underwaterArea: toStringNumber(detail.underwaterArea),
			otherArea: toStringNumber(detail.otherArea),
			soilQualityIndex: toStringNumber(detail.soilQualityIndex),
			calculatedVolume: toStringNumber(detail.calculatedVolume),
			volumeGrowth: toStringNumber(detail.volumeGrowth)
		};
	}

	async function saveCadaster(event: SubmitEvent) {
		event.preventDefault();
		if (!cadaster || !isEditMode) return;

		isSaving = true;
		errorMessage = '';
		successMessage = '';

		const payload: CadasterUpdateDto = {
			id: cadaster.id,
			cadastralNumber: form.cadastralNumber.trim(),
			forestArea: parseNumber(form.forestArea),
			arableArea: parseNumber(form.arableArea),
			grasslandArea: parseNumber(form.grasslandArea),
			yardArea: parseNumber(form.yardArea),
			buildingFootprintArea: parseNumber(form.buildingFootprintArea),
			underwaterArea: parseNumber(form.underwaterArea),
			otherArea: parseNumber(form.otherArea),
			soilQualityIndex: parseNumber(form.soilQualityIndex),
			calculatedVolume: parseNumber(form.calculatedVolume),
			volumeGrowth: parseNumber(form.volumeGrowth),
			landPropertyId: cadaster.landPropertyId
		};

		try {
			const updated = await cadasterService.update(cadaster.id, payload);
			cadaster = updated;
			forestStands = Array.isArray(updated.forestStands)
				? sortForestStandsByNumber(updated.forestStands)
				: [];
			fillForm(updated);
			isEditMode = false;
			successMessage = 'Kataster uuendati edukalt.';
		} catch {
			errorMessage = 'Muudatuste salvestamine ebaõnnestus.';
		} finally {
			isSaving = false;
		}
	}

	function startEdit() {
		successMessage = '';
		errorMessage = '';
		isEditMode = true;
	}

	function cancelEdit() {
		if (cadaster) fillForm(cadaster);
		errorMessage = '';
		isEditMode = false;
	}

	function formatNumber(value: number | null | undefined, unit = ''): string {
		if (typeof value !== 'number' || !Number.isFinite(value)) return '—';
		const formatted = value.toLocaleString('et-EE', { maximumFractionDigits: 2 });
		return unit ? `${formatted} ${unit}` : formatted;
	}

	const areaFields = [
		{ key: 'forestArea', label: 'Metsamaa' },
		{ key: 'arableArea', label: 'Haritav maa' },
		{ key: 'grasslandArea', label: 'Rohumaa' },
		{ key: 'yardArea', label: 'Õueala' },
		{ key: 'buildingFootprintArea', label: 'Hoonete alune' },
		{ key: 'underwaterArea', label: 'Veealune' },
		{ key: 'otherArea', label: 'Muu' }
	] as const;

	$effect(() => {
		if (cadaster) {
			fillForm(cadaster);
		}
	});
</script>

{#if isLoading}
	<div class="flex items-center gap-3 py-16 text-sm text-ink-muted">
		<span class="size-4 animate-spin rounded-full border-2 border-forest-200 border-t-forest-600"
		></span>
		Laetakse katastrit...
	</div>
{:else if cadaster}
	<div class="space-y-6">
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
						LandPropertyId: cadaster.landPropertyId
					})}>{cadaster.landPropertyName}</a
				>
				<Icon name="chevron-right" size={14} class="text-ink-subtle" />
				<span class="text-ink tabular-nums">{cadaster.cadastralNumber}</span>
			</nav>

			<header class="mt-3 flex flex-wrap items-start justify-between gap-4">
				<div class="min-w-0">
					<p class="text-xs font-semibold tracking-wider text-forest-600 uppercase">Kataster</p>
					<h1 class="mt-1 text-2xl font-bold tracking-tight text-ink tabular-nums">
						{cadaster.cadastralNumber}
					</h1>
					<div class="mt-2 flex flex-wrap items-center gap-2 text-sm text-ink-muted">
						<span>Kinnistu</span>
						<a
							class="font-semibold text-forest-700 hover:underline"
							href={resolve('/admin/[CompanyId]/landproperty/[LandPropertyId]', {
								CompanyId: companyId,
								LandPropertyId: cadaster.landPropertyId
							})}>{cadaster.landPropertyName}</a
						>
						<FscBadge isFsc={cadaster.landPropertyIsFsc} />
					</div>
				</div>
				<div class="flex flex-wrap gap-2">
					<Button
						variant="primary"
						href={resolve('/admin/[CompanyId]/cadaster/[CadasterId]/activity/new', {
							CompanyId: companyId,
							CadasterId: cadaster.id
						})}
					>
						<Icon name="activity" size={16} />
						Logi tegevus
					</Button>
					<Button onclick={() => (showWorkOrderModal = true)} disabled={isLoading}>
						<Icon name="clipboard" size={16} />
						Saada töökäsk
					</Button>
					{#if !isEditMode}
						<Button onclick={startEdit} disabled={isSaving}>Luba muutmine</Button>
					{/if}
				</div>
			</header>
		</div>

		<!-- Key figures -->
		<div class="grid grid-cols-2 gap-4 lg:grid-cols-4">
			<div class="ui-stat">
				<p class="ui-stat-label">Metsamaa</p>
				<p class="ui-stat-value">{formatNumber(cadaster.forestArea, 'ha')}</p>
			</div>
			<div class="ui-stat">
				<p class="ui-stat-label">Arvutatud maht</p>
				<p class="ui-stat-value">{formatNumber(cadaster.calculatedVolume, 'tm')}</p>
			</div>
			<div class="ui-stat">
				<p class="ui-stat-label">Mahukasv</p>
				<p class="ui-stat-value">{formatNumber(cadaster.volumeGrowth, 'tm/a')}</p>
			</div>
			<div class="ui-stat">
				<p class="ui-stat-label">Boniteet</p>
				<p class="ui-stat-value">{formatNumber(cadaster.soilQualityIndex)}</p>
			</div>
		</div>

		<div class="grid gap-6 lg:grid-cols-[minmax(0,1fr)_24rem]">
			<!-- Editable details -->
			<form
				id="cadaster-form"
				onsubmit={saveCadaster}
				class="ui-card self-start"
				class:ui-card-editing={isEditMode}
			>
				<div class="ui-card-title flex items-center justify-between">
					<h2>Andmed</h2>
					{#if isEditMode}
						<Badge tone="forest">Muutmisrežiim</Badge>
					{:else}
						<span class="text-xs font-medium text-ink-subtle"
							>Muutmiseks vajuta „Luba muutmine”</span
						>
					{/if}
				</div>

				<div class="space-y-6 p-5">
					<fieldset>
						<legend class="ui-section-label">Detailid</legend>
						<div class="mt-3 grid gap-4 sm:grid-cols-3">
							<label class="ui-field">
								<span class="ui-label">Boniteet</span>
								<input
									type="number"
									min="0"
									max="4"
									bind:value={form.soilQualityIndex}
									readonly={!isEditMode}
									class="ui-input"
								/>
							</label>
							<label class="ui-field">
								<span class="ui-label">Arvutatud maht (tm)</span>
								<input
									type="number"
									bind:value={form.calculatedVolume}
									readonly={!isEditMode}
									class="ui-input"
								/>
							</label>
							<label class="ui-field">
								<span class="ui-label">Mahukasv (tm/a)</span>
								<input
									type="number"
									step="any"
									bind:value={form.volumeGrowth}
									readonly={!isEditMode}
									class="ui-input"
								/>
							</label>
						</div>
					</fieldset>

					<fieldset>
						<legend class="ui-section-label">Pindala jaotus</legend>
						<div class="mt-3 grid grid-cols-2 gap-4 sm:grid-cols-3 xl:grid-cols-4">
							{#each areaFields as field (field.key)}
								<label class="ui-field">
									<span class="ui-label">{field.label}</span>
									<input
										type="number"
										step="any"
										bind:value={form[field.key]}
										readonly={!isEditMode}
										class="ui-input"
									/>
								</label>
							{/each}
						</div>
					</fieldset>
				</div>

				{#if errorMessage || successMessage}
					<div class="px-5 pb-4">
						{#if errorMessage}
							<p class="rounded-control bg-danger-50 px-3 py-2 text-sm font-medium text-danger-600">
								{errorMessage}
							</p>
						{:else}
							<p class="rounded-control bg-forest-50 px-3 py-2 text-sm font-medium text-forest-800">
								{successMessage}
							</p>
						{/if}
					</div>
				{/if}

				{#if isEditMode}
					<div class="flex justify-end gap-2 border-t border-line bg-surface-muted px-5 py-3">
						<Button variant="ghost" onclick={cancelEdit} disabled={isSaving}>Tühista</Button>
						<Button variant="primary" type="submit" disabled={isSaving}>
							{isSaving ? 'Salvestamine...' : 'Salvesta muudatused'}
						</Button>
					</div>
				{/if}
			</form>

			<!-- Forest stands: one button per stand -->
			<section class="ui-card self-start">
				<div class="ui-card-title flex items-center justify-between">
					<h2>Eraldised</h2>
					<span class="ui-count">{forestStands.length}</span>
				</div>
				{#if forestStands.length === 0}
					<div class="flex flex-col items-center px-6 py-10 text-center">
						<span class="grid size-11 place-items-center rounded-full bg-forest-50 text-forest-600">
							<Icon name="tree" size={20} />
						</span>
						<p class="mt-3 text-sm text-ink-muted">Eraldisi ei leitud.</p>
					</div>
				{:else}
					<div class="grid grid-cols-2 gap-2.5 p-4" aria-label="Eraldised">
						{#each forestStands as stand (stand.id)}
							<a
								class="stand-tile"
								class:inactive={!stand.isActive}
								href={resolve('/admin/[CompanyId]/foreststand/[ForestStandId]', {
									CompanyId: companyId,
									ForestStandId: stand.id
								})}
								aria-label={`Ava eraldis ${stand.number}`}
							>
								<span class="flex items-center justify-between">
									<span class="text-lg font-bold tabular-nums">#{stand.number}</span>
									<Icon name="arrow-right" size={15} class="stand-arrow" />
								</span>
								<span class="mt-1 block text-xs tabular-nums opacity-80">
									{formatNumber(stand.area, 'ha')} · {formatNumber(stand.totalVolume, 'tm')}
								</span>
							</a>
						{/each}
					</div>
				{/if}
			</section>
		</div>

		<!-- Map -->
		<section class="ui-card">
			<div class="ui-card-title flex items-center gap-2">
				<Icon name="map" size={17} class="text-forest-600" />
				<h2>Katastriüksus kaardil</h2>
			</div>
			<div class="map-wrap">
				<CadastralMap tunnus={cadaster.cadastralNumber} />
			</div>
		</section>

		<!-- Activities -->
		<section class="ui-card">
			<div class="ui-card-title flex items-center justify-between">
				<h2>Tegevused</h2>
				<span class="ui-count">{activities.length}</span>
			</div>
			{#if activities.length === 0}
				<div class="flex flex-col items-center px-6 py-12 text-center">
					<span class="grid size-11 place-items-center rounded-full bg-forest-50 text-forest-600">
						<Icon name="activity" size={20} />
					</span>
					<p class="mt-3 text-sm text-ink-muted">Selle katastri tegevusi ei leitud.</p>
				</div>
			{:else}
				<div class="overflow-x-auto">
					<table class="w-full text-left text-sm whitespace-nowrap">
						<thead>
							<tr class="ui-thead-row">
								<th class="ui-th">Kuupäev</th>
								<th class="ui-th">Tüüp</th>
								<th class="ui-th">Eraldis</th>
								<th class="ui-th">Kasutaja</th>
								<th class="ui-th text-right">Kogus</th>
								<th class="ui-th">Kirjeldus</th>
							</tr>
						</thead>
						<tbody class="divide-y divide-line">
							{#each activities as activity, i (activity.id)}
								<tr
									class="transition-colors hover:bg-forest-100/60 {i % 2 === 1
										? 'bg-surface-stripe'
										: ''}"
								>
									<td class="ui-td text-ink tabular-nums">{formatDateTime(activity.date)}</td>
									<td class="ui-td font-semibold text-ink">{activity.activityTypeName || '—'}</td>
									<td class="ui-td text-ink tabular-nums">{forestStandLabel(activity)}</td>
									<td class="ui-td text-ink">{formatUserName(activity) || '—'}</td>
									<td class="ui-td text-right text-ink tabular-nums"
										>{formatActivityQuantity(activity)}</td
									>
									<td
										class="ui-td max-w-md truncate text-ink-muted"
										title={activity.description || undefined}>{activity.description || '—'}</td
									>
								</tr>
							{/each}
						</tbody>
					</table>
				</div>
			{/if}
		</section>
	</div>
{/if}

<WorkOrderModal
	open={showWorkOrderModal}
	cadasterId={cadaster?.id ?? ''}
	forestStandId={null}
	workOrder={null}
	onclose={() => (showWorkOrderModal = false)}
	oncreated={() => {}}
/>

<style>
	.stand-tile {
		display: block;
		border-radius: 0.75rem;
		background: var(--forest-700);
		padding: 0.75rem 0.875rem;
		color: #fff;
		box-shadow: 0 1px 2px rgba(16, 32, 24, 0.12);
		transition:
			background-color 0.15s ease,
			transform 0.1s ease;
	}

	.stand-tile:hover {
		background: var(--forest-800);
	}

	.stand-tile:active {
		transform: translateY(1px);
	}

	.stand-tile:focus-visible {
		outline: none;
		box-shadow: 0 0 0 3px rgba(43, 111, 82, 0.35);
	}

	.stand-tile.inactive {
		background: var(--forest-50);
		color: var(--forest-900);
		box-shadow: inset 0 0 0 1px var(--forest-200);
	}

	.stand-tile.inactive:hover {
		background: var(--forest-100);
	}

	.stand-tile :global(.stand-arrow) {
		opacity: 0.6;
		transition:
			transform 0.15s ease,
			opacity 0.15s ease;
	}

	.stand-tile:hover :global(.stand-arrow) {
		opacity: 1;
		transform: translateX(2px);
	}

	.map-wrap :global(.map) {
		border-radius: 0;
	}
</style>

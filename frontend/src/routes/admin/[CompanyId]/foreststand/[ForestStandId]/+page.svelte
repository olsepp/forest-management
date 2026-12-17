<script lang="ts">
	import { page } from '$app/stores';
	import { resolve } from '$app/paths';
	import { forestStandService } from '$lib/services/forest-stand';
	import FscBadge from '$lib/components/shared/FscBadge.svelte';
	import WorkOrderModal from '$lib/components/admin/WorkOrderModal.svelte';
	import Badge from '$lib/components/ui/Badge.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';
	import type {
		ActivityListDto,
		ForestStandDto,
		ForestStandUpdateDto,
		CadasterSummaryDto
	} from '$lib/dtos/forest-stand/forest-stand.dto';
	import { formatUserName } from '$lib/utils/format-user';

	let {
		data
	}: {
		data: {
			forestStand: ForestStandDto | null;
			cadaster: CadasterSummaryDto;
			activities: ActivityListDto[];
		};
	} = $props();

	let forestStand = $derived(data.forestStand);
	let cadaster = $derived(data.cadaster);
	let linkedLandPropertyId = $derived(
		cadaster?.landPropertyId ?? forestStand?.landPropertyId ?? ''
	);
	let linkedLandPropertyName = $derived(
		cadaster?.landPropertyName ?? forestStand?.landPropertyName ?? ''
	);
	let activities = $derived(data.activities ?? []);
	let isLoading = $derived(!forestStand);
	let isSaving = $state(false);
	let isEditMode = $state(false);
	let showWorkOrderModal = $state(false);
	let errorMessage = $state('');
	let successMessage = $state('');
	const companyId = $derived($page.params.CompanyId ?? '');

	let form = $state({
		number: '',
		area: '',
		totalVolume: '',
		isActive: true,
		validFrom: '',
		validTo: ''
	});

	function toStringNumber(value: number | null | undefined): string {
		if (typeof value !== 'number' || Number.isNaN(value)) return '';
		return String(value);
	}

	function parseNumber(value: string): number {
		const parsed = Number(value);
		return Number.isFinite(parsed) ? parsed : 0;
	}

	function toDateInputValue(value: string | null): string {
		if (!value) return '';
		const date = new Date(value);
		if (Number.isNaN(date.getTime())) return '';
		return date.toISOString().slice(0, 10);
	}

	function toApiDateTime(value: string): string | null {
		if (!value) return null;
		const date = new Date(`${value}T00:00:00`);
		if (Number.isNaN(date.getTime())) return null;
		return date.toISOString();
	}

	function formatDate(value: string | null): string {
		if (!value) return '—';
		const date = new Date(value);
		if (Number.isNaN(date.getTime())) return '—';
		return date.toLocaleDateString();
	}

	function fillForm(detail: ForestStandDto): void {
		form = {
			number: toStringNumber(detail.number),
			area: toStringNumber(detail.area),
			totalVolume: toStringNumber(detail.totalVolume),
			isActive: !!detail.isActive,
			validFrom: toDateInputValue(detail.validFrom),
			validTo: toDateInputValue(detail.validTo)
		};
	}

	function startEdit() {
		successMessage = '';
		errorMessage = '';
		isEditMode = true;
	}

	function cancelEdit() {
		if (forestStand) fillForm(forestStand);
		errorMessage = '';
		isEditMode = false;
	}

	function formatNumber(value: number | null | undefined, unit = ''): string {
		if (typeof value !== 'number' || !Number.isFinite(value)) return '—';
		const formatted = value.toLocaleString('et-EE', { maximumFractionDigits: 2 });
		return unit ? `${formatted} ${unit}` : formatted;
	}

	let volumePerHectare = $derived(
		forestStand && forestStand.area > 0 ? forestStand.totalVolume / forestStand.area : null
	);

	$effect(() => {
		if (forestStand) {
			fillForm(forestStand);
		}
	});

	async function saveForestStand(event: SubmitEvent) {
		event.preventDefault();
		if (!forestStand || !isEditMode) return;

		const payload: ForestStandUpdateDto = {
			id: forestStand.id,
			number: parseNumber(form.number),
			area: parseNumber(form.area),
			totalVolume: parseNumber(form.totalVolume),
			isActive: form.isActive,
			validFrom: toApiDateTime(form.validFrom) ?? forestStand.validFrom,
			validTo: toApiDateTime(form.validTo),
			cadasterId: forestStand.cadasterId
		};

		isSaving = true;
		errorMessage = '';
		successMessage = '';

		try {
			const updated = await forestStandService.update(forestStand.id, payload);
			forestStand = updated;
			fillForm(updated);
			isEditMode = false;
			successMessage = 'Eraldis uuendati edukalt.';
		} catch {
			errorMessage = 'Muudatuste salvestamine ebaõnnestus.';
		} finally {
			isSaving = false;
		}
	}
</script>

{#if isLoading}
	<div class="flex items-center gap-3 py-16 text-sm text-ink-muted">
		<span class="size-4 animate-spin rounded-full border-2 border-forest-200 border-t-forest-600"
		></span>
		Laetakse eraldise detaile...
	</div>
{:else if forestStand}
	<div class="space-y-6">
		<div>
			<nav class="flex flex-wrap items-center gap-1.5 text-sm text-ink-muted" aria-label="Asukoht">
				<a
					class="font-medium transition-colors hover:text-forest-700"
					href={resolve('/admin/[CompanyId]/landproperty', { CompanyId: companyId })}>Kinnistud</a
				>
				{#if linkedLandPropertyId && linkedLandPropertyName}
					<Icon name="chevron-right" size={14} class="text-ink-subtle" />
					<a
						class="font-medium transition-colors hover:text-forest-700"
						href={resolve('/admin/[CompanyId]/landproperty/[LandPropertyId]', {
							CompanyId: companyId,
							LandPropertyId: linkedLandPropertyId
						})}>{linkedLandPropertyName}</a
					>
				{/if}
				<Icon name="chevron-right" size={14} class="text-ink-subtle" />
				<a
					class="font-medium tabular-nums transition-colors hover:text-forest-700"
					href={resolve('/admin/[CompanyId]/cadaster/[CadasterId]', {
						CompanyId: companyId,
						CadasterId: forestStand.cadasterId
					})}>{forestStand.cadasterCadastralNumber}</a
				>
				<Icon name="chevron-right" size={14} class="text-ink-subtle" />
				<span class="text-ink">Eraldis {forestStand.number}</span>
			</nav>

			<header class="mt-3 flex flex-wrap items-start justify-between gap-4">
				<div class="min-w-0">
					<p class="text-xs font-semibold tracking-wider text-forest-600 uppercase">Eraldis</p>
					<h1 class="mt-1 flex items-center gap-3 text-2xl font-bold tracking-tight text-ink">
						<span class="tabular-nums">Eraldis {forestStand.number}</span>
						<Badge tone={forestStand.isActive ? 'forest' : 'neutral'} dot>
							{forestStand.isActive ? 'Aktiivne' : 'Mitteaktiivne'}
						</Badge>
					</h1>
					<div class="mt-2 flex flex-wrap items-center gap-2 text-sm text-ink-muted">
						<span>Kataster</span>
						<a
							class="font-semibold text-forest-700 tabular-nums hover:underline"
							href={resolve('/admin/[CompanyId]/cadaster/[CadasterId]', {
								CompanyId: companyId,
								CadasterId: forestStand.cadasterId
							})}>{forestStand.cadasterCadastralNumber}</a
						>
						{#if linkedLandPropertyId && linkedLandPropertyName}
							<span class="text-line-strong">•</span>
							<span>Kinnistu</span>
							<a
								class="font-semibold text-forest-700 hover:underline"
								href={resolve('/admin/[CompanyId]/landproperty/[LandPropertyId]', {
									CompanyId: companyId,
									LandPropertyId: linkedLandPropertyId
								})}>{linkedLandPropertyName}</a
							>
							<FscBadge isFsc={forestStand.landPropertyIsFsc} />
						{/if}
					</div>
				</div>
				<div class="flex flex-wrap gap-2">
					<Button
						variant="primary"
						href={resolve('/admin/[CompanyId]/foreststand/[ForestStandId]/activity/new', {
							CompanyId: companyId,
							ForestStandId: forestStand.id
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
				<p class="ui-stat-label">Pindala</p>
				<p class="ui-stat-value">{formatNumber(forestStand.area, 'ha')}</p>
			</div>
			<div class="ui-stat">
				<p class="ui-stat-label">Kogumaht</p>
				<p class="ui-stat-value">{formatNumber(forestStand.totalVolume, 'tm')}</p>
			</div>
			<div class="ui-stat">
				<p class="ui-stat-label">Maht hektari kohta</p>
				<p class="ui-stat-value">{formatNumber(volumePerHectare, 'tm/ha')}</p>
			</div>
			<div class="ui-stat">
				<p class="ui-stat-label">Kehtib</p>
				<p class="ui-stat-value text-lg!">
					{formatDate(forestStand.validFrom)} – {forestStand.validTo
						? formatDate(forestStand.validTo)
						: '…'}
				</p>
			</div>
		</div>

		<!-- Editable details -->
		<form
			id="foreststand-form"
			onsubmit={saveForestStand}
			class="ui-card"
			class:ui-card-editing={isEditMode}
		>
			<div class="ui-card-title flex items-center justify-between">
				<h2>Andmed</h2>
				{#if isEditMode}
					<Badge tone="forest">Muutmisrežiim</Badge>
				{:else}
					<span class="text-xs font-medium text-ink-subtle">Muutmiseks vajuta „Luba muutmine”</span>
				{/if}
			</div>

			<div class="grid gap-4 p-5 sm:grid-cols-3 xl:grid-cols-5">
				<label class="ui-field">
					<span class="ui-label">Eraldise nr</span>
					<input
						type="number"
						min="0"
						bind:value={form.number}
						readonly={!isEditMode}
						class="ui-input"
					/>
				</label>
				<label class="ui-field">
					<span class="ui-label">Pindala (ha)</span>
					<input
						type="number"
						step="any"
						bind:value={form.area}
						readonly={!isEditMode}
						class="ui-input"
					/>
				</label>
				<label class="ui-field">
					<span class="ui-label">Kogumaht (tm)</span>
					<input
						type="number"
						bind:value={form.totalVolume}
						readonly={!isEditMode}
						class="ui-input"
					/>
				</label>
				<label class="ui-field">
					<span class="ui-label">Kehtib alates</span>
					<input type="date" bind:value={form.validFrom} readonly={!isEditMode} class="ui-input" />
				</label>
				<label class="ui-field">
					<span class="ui-label">Kehtib kuni</span>
					<input type="date" bind:value={form.validTo} readonly={!isEditMode} class="ui-input" />
				</label>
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

		<!-- Activities -->
		<section class="ui-card">
			<div class="ui-card-title flex items-center justify-between">
				<h2>Hiljutised tegevused</h2>
				<span class="ui-count">{activities.length}</span>
			</div>
			{#if activities.length === 0}
				<div class="flex flex-col items-center px-6 py-12 text-center">
					<span class="grid size-11 place-items-center rounded-full bg-forest-50 text-forest-600">
						<Icon name="activity" size={20} />
					</span>
					<p class="mt-3 text-sm text-ink-muted">Selle eraldise tegevusi ei leitud.</p>
				</div>
			{:else}
				<div class="overflow-x-auto">
					<table class="w-full text-left text-sm whitespace-nowrap">
						<thead>
							<tr class="ui-thead-row">
								<th class="ui-th">Kuupäev</th>
								<th class="ui-th">Tüüp</th>
								<th class="ui-th">Kirjeldus</th>
								<th class="ui-th text-right">Kogus</th>
								<th class="ui-th">Kasutaja</th>
								<th class="ui-th w-16"><span class="sr-only">Ava</span></th>
							</tr>
						</thead>
						<tbody class="divide-y divide-line">
							{#each activities as activity, i (activity.id)}
								<tr
									class="transition-colors hover:bg-forest-100/60 {i % 2 === 1
										? 'bg-surface-stripe'
										: ''}"
								>
									<td class="ui-td text-ink tabular-nums">{formatDate(activity.date)}</td>
									<td class="ui-td font-semibold text-ink">{activity.activityTypeName}</td>
									<td
										class="ui-td max-w-md truncate text-ink-muted"
										title={activity.description || undefined}>{activity.description || '—'}</td
									>
									<td class="ui-td text-right text-ink tabular-nums"
										>{activity.quantity}{activity.unit ? ` ${activity.unit}` : ''}</td
									>
									<td class="ui-td text-ink">{formatUserName(activity)}</td>
									<td class="ui-td py-2 text-right">
										<Button
											variant="ghost"
											size="sm"
											iconOnly
											href={resolve('/admin/[CompanyId]/activity/[ActivityId]', {
												CompanyId: companyId,
												ActivityId: activity.id
											})}
											aria-label="Ava tegevus"
											title="Ava"
										>
											<Icon name="arrow-right" size={16} />
										</Button>
									</td>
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
	forestStandId={forestStand?.id ?? null}
	workOrder={null}
	onclose={() => (showWorkOrderModal = false)}
	oncreated={() => {}}
/>

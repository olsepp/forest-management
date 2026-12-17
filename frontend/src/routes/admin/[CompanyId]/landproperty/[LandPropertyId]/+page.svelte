<script lang="ts">
	import { page } from '$app/stores';
	import { resolve } from '$app/paths';
	import { landPropertyService } from '$lib/services/land-property';
	import FscBadge from '$lib/components/shared/FscBadge.svelte';
	import Badge from '$lib/components/ui/Badge.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';
	import Switch from '$lib/components/ui/Switch.svelte';
	import type {
		PropertyStatus,
		LandPropertyDto,
		LandPropertyUpdateDto,
		CadasterLinkDto,
		ActivityDto
	} from '$lib/dtos/land-property/land-property.dto';
	import { formatUserName } from '$lib/utils/format-user';

	let {
		data
	}: {
		data: {
			property: LandPropertyDto | null;
			cadasters: CadasterLinkDto[];
			activities: ActivityDto[];
		};
	} = $props();

	let property = $derived(data.property);
	let cadasters = $derived(data.cadasters ?? []);
	let activities = $derived(data.activities ?? []);
	let isEditMode = $state(false);
	let isSaving = $state(false);
	let errorMessage = $state('');
	let successMessage = $state('');
	let cadasterErrorMessage = $state('');
	let activityErrorMessage = $state('');
	let companyId = $derived($page.params.CompanyId ?? '');

	let form = $state({
		name: '',
		registrationNumber: '',
		county: '',
		parish: '',
		village: '',
		boughtDate: '',
		soldDate: '',
		status: 'Inactive' as PropertyStatus,
		isFsc: false
	});

	function normalizeStatus(status: LandPropertyDto['status']): PropertyStatus {
		if (typeof status === 'string') {
			const s = status.toLowerCase();
			if (s === 'active') return 'Active';
			if (s === 'sold') return 'Sold';
			return 'Inactive';
		}

		if (typeof status === 'number') {
			if (status === 0) return 'Active';
			if (status === 2) return 'Sold';
			return 'Inactive';
		}

		return 'Inactive';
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

	function toApiStatus(status: PropertyStatus): number {
		if (status === 'Active') return 0;
		if (status === 'Sold') return 2;
		return 1;
	}

	function fillForm(detail: LandPropertyDto): void {
		form = {
			name: detail.name ?? '',
			registrationNumber:
				typeof detail.registrationNumber === 'number' ? String(detail.registrationNumber) : '',
			county: detail.county ?? '',
			parish: detail.parish ?? '',
			village: detail.village ?? '',
			boughtDate: toDateInputValue(detail.boughtDate),
			soldDate: toDateInputValue(detail.soldDate),
			status: normalizeStatus(detail.status),
			isFsc: !!detail.isFsc
		};
	}

	$effect(() => {
		if (property) {
			fillForm(property);
		}
	});

	function formatDateTime(value: string): string {
		const date = new Date(value);
		if (Number.isNaN(date.getTime())) return '—';
		return date.toLocaleString();
	}

	function formatActivityQuantity(item: ActivityDto): string {
		const quantity =
			typeof item.quantity === 'number' && Number.isFinite(item.quantity) ? item.quantity : 0;
		return item.unit ? `${quantity} ${item.unit}` : String(quantity);
	}

	function forestStandLabel(item: ActivityDto): string {
		if (
			typeof item.forestStandNumber === 'number' &&
			Number.isFinite(item.forestStandNumber) &&
			item.forestStandNumber > 0
		) {
			return String(item.forestStandNumber);
		}

		return '—';
	}

	function applicationStatusLabel(status: number | null): string {
		if (status === null || typeof status !== 'number') return '—';
		if (status === 0) return 'Ootel';
		if (status === 1) return 'Kinnitatud';
		if (status === 2) return 'Tagasi lükatud';
		return String(status);
	}

	const statusLabels: Record<PropertyStatus, string> = {
		Active: 'Aktiivne',
		Inactive: 'Mitteaktiivne',
		Sold: 'Müüdud'
	};

	const statusTones: Record<PropertyStatus, 'forest' | 'neutral' | 'amber'> = {
		Active: 'forest',
		Inactive: 'neutral',
		Sold: 'amber'
	};

	function applicationStatusTone(status: number | null): 'amber' | 'forest' | 'danger' | 'neutral' {
		if (status === 0) return 'amber';
		if (status === 1) return 'forest';
		if (status === 2) return 'danger';
		return 'neutral';
	}

	function startEdit() {
		successMessage = '';
		errorMessage = '';
		isEditMode = true;
	}

	function cancelEdit() {
		if (property) fillForm(property);
		errorMessage = '';
		isEditMode = false;
	}

	async function saveProperty(event: SubmitEvent) {
		event.preventDefault();
		if (!property || !isEditMode) return;

		const registrationNumber = Number(form.registrationNumber);
		if (!Number.isFinite(registrationNumber)) {
			errorMessage = 'Registrinumber peab olema korrektne number.';
			return;
		}

		const payload: LandPropertyUpdateDto = {
			id: property.id,
			name: form.name.trim(),
			registrationNumber,
			county: form.county.trim(),
			parish: form.parish.trim(),
			village: form.village.trim(),
			boughtDate: toApiDateTime(form.boughtDate),
			soldDate: toApiDateTime(form.soldDate),
			status: toApiStatus(form.status),
			companyId: property.companyId,
			isFsc: form.isFsc
		};

		isSaving = true;
		errorMessage = '';
		successMessage = '';

		try {
			const updated = await landPropertyService.update(property.id, payload);
			property = updated;
			fillForm(updated);
			isEditMode = false;
			successMessage = 'Kinnistu uuendati edukalt.';
		} catch (e) {
			const err = e as Error;
			if (err.message?.includes('404')) {
				errorMessage = 'Kinnistut ei leitud.';
			} else if (err.message?.includes('400')) {
				errorMessage = 'Valideerimine ebaõnnestus. Kontrollige sisestatud väärtusi.';
			} else {
				errorMessage = 'Muudatuste salvestamine ebaõnnestus.';
			}
		} finally {
			isSaving = false;
		}
	}
</script>

{#if !property}
	<div class="flex items-center gap-3 py-16 text-sm text-ink-muted">
		<span class="size-4 animate-spin rounded-full border-2 border-forest-200 border-t-forest-600"
		></span>
		Laetakse kinnistut...
	</div>
{:else}
	{@const savedStatus = normalizeStatus(property.status)}
	<div class="space-y-6">
		<div>
			<button
				type="button"
				class="-ml-1 inline-flex items-center gap-1 rounded-md px-1 py-0.5 text-sm font-medium text-ink-muted transition-colors hover:text-forest-700"
				onclick={() => window.history.back()}
			>
				<Icon name="chevron-left" size={16} />
				Tagasi kinnistute juurde
			</button>

			<header class="mt-3 flex flex-wrap items-start justify-between gap-4">
				<div class="min-w-0">
					<p class="text-xs font-semibold tracking-wider text-forest-600 uppercase">Kinnistu</p>
					<h1 class="mt-1 text-2xl font-bold tracking-tight text-ink">{property.name}</h1>
					<div class="mt-2 flex flex-wrap items-center gap-x-3 gap-y-2 text-sm text-ink-muted">
						<Badge tone={statusTones[savedStatus]} dot>{statusLabels[savedStatus]}</Badge>
						<FscBadge isFsc={property.isFsc} />
						<span class="tabular-nums">Reg. nr {property.registrationNumber}</span>
						<span class="text-line-strong">•</span>
						<span
							>{[property.county, property.parish, property.village]
								.filter(Boolean)
								.join(', ')}</span
						>
					</div>
				</div>
				{#if !isEditMode}
					<Button variant="secondary" onclick={startEdit}>Luba muutmine</Button>
				{/if}
			</header>
		</div>

		<div class="grid gap-6 lg:grid-cols-[minmax(0,1fr)_22rem]">
			<div class="space-y-6">
				<!-- Read-only details -->
				<section class="ui-card">
					<h2 class="ui-card-title">Andmed</h2>
					<dl class="grid grid-cols-[repeat(auto-fill,minmax(12rem,1fr))] gap-x-6 gap-y-5 p-5">
						<div>
							<dt class="ui-dt">Registrinumber</dt>
							<dd class="ui-dd tabular-nums">{property.registrationNumber}</dd>
						</div>
						<div>
							<dt class="ui-dt">Maakond</dt>
							<dd class="ui-dd">{property.county || '—'}</dd>
						</div>
						<div>
							<dt class="ui-dt">Vald</dt>
							<dd class="ui-dd">{property.parish || '—'}</dd>
						</div>
						<div>
							<dt class="ui-dt">Küla</dt>
							<dd class="ui-dd">{property.village || '—'}</dd>
						</div>
						<div>
							<dt class="ui-dt">Ettevõte</dt>
							<dd class="ui-dd">{property.companyName || '—'}</dd>
						</div>
					</dl>
					<p class="border-t border-line px-5 py-3 font-mono text-[0.6875rem] text-ink-subtle">
						ID: {property.id}
					</p>
				</section>

				<!-- Editable fields -->
				<form
					id="property-form"
					onsubmit={saveProperty}
					class="ui-card"
					class:ui-card-editing={isEditMode}
				>
					<div class="ui-card-title flex items-center justify-between">
						<h2>Haldus</h2>
						{#if isEditMode}
							<Badge tone="forest">Muutmisrežiim</Badge>
						{:else}
							<span class="text-xs font-medium text-ink-subtle"
								>Muutmiseks vajuta „Luba muutmine”</span
							>
						{/if}
					</div>

					<div class="grid gap-x-5 gap-y-4 p-5 sm:grid-cols-2">
						<label class="ui-field">
							<span class="ui-label">Olek</span>
							<select bind:value={form.status} disabled={!isEditMode} class="ui-input">
								<option value="Active">Aktiivne</option>
								<option value="Inactive">Mitteaktiivne</option>
								<option value="Sold">Müüdud</option>
							</select>
						</label>
						<div class="ui-field">
							<span class="ui-label">FSC sertifikaat</span>
							<Switch bind:checked={form.isFsc} disabled={!isEditMode} class="-ml-2 self-start">
								{form.isFsc ? 'Aktiivne' : 'Puudub'}
							</Switch>
						</div>
						<label class="ui-field">
							<span class="ui-label">Ostukuupäev</span>
							<input
								type="date"
								bind:value={form.boughtDate}
								disabled={!isEditMode}
								class="ui-input"
							/>
						</label>
						<label class="ui-field">
							<span class="ui-label">Müügikuupäev</span>
							<input
								type="date"
								bind:value={form.soldDate}
								disabled={!isEditMode}
								class="ui-input"
							/>
						</label>
					</div>

					{#if errorMessage || successMessage}
						<div class="px-5 pb-4">
							{#if errorMessage}
								<p
									class="rounded-control bg-danger-50 px-3 py-2 text-sm font-medium text-danger-600"
								>
									{errorMessage}
								</p>
							{:else}
								<p
									class="rounded-control bg-forest-50 px-3 py-2 text-sm font-medium text-forest-800"
								>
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
			</div>

			<!-- Cadastral units -->
			<section class="ui-card self-start">
				<div class="ui-card-title flex items-center justify-between">
					<h2>Katastriüksused</h2>
					<span class="ui-count">{cadasters.length}</span>
				</div>
				{#if cadasterErrorMessage}
					<p class="p-5 text-sm text-danger-600">{cadasterErrorMessage}</p>
				{:else if cadasters.length === 0}
					<p class="p-5 text-sm text-ink-muted">Katastriüksusi ei leitud.</p>
				{:else}
					<ul class="divide-y divide-line">
						{#each cadasters as cadaster (cadaster.id)}
							<li>
								<a
									href={resolve('/admin/[CompanyId]/cadaster/[CadasterId]', {
										CompanyId: companyId,
										CadasterId: cadaster.id
									})}
									class="group flex items-center gap-3 px-5 py-3.5 transition-colors hover:bg-forest-50"
								>
									<span
										class="grid size-9 shrink-0 place-items-center rounded-lg bg-forest-100 text-forest-700"
									>
										<Icon name="map" size={17} />
									</span>
									<span class="min-w-0 flex-1">
										<span
											class="block font-semibold text-ink tabular-nums group-hover:text-forest-800"
										>
											{cadaster.cadastralNumber || cadaster.id}
										</span>
										<!-- forestStandCount is not shown: the API currently returns 0 for it -->
										{#if typeof cadaster.forestArea === 'number'}
											<span class="block text-xs text-ink-muted"
												>{cadaster.forestArea} ha metsa</span
											>
										{/if}
									</span>
									<Icon
										name="chevron-right"
										size={16}
										class="text-ink-subtle group-hover:text-forest-700"
									/>
								</a>
							</li>
						{/each}
					</ul>
				{/if}
			</section>
		</div>

		<!-- Activities -->
		<section class="ui-card">
			<div class="ui-card-title flex items-center justify-between">
				<h2>Tegevused</h2>
				<span class="ui-count">{activities.length}</span>
			</div>
			{#if activityErrorMessage}
				<p class="p-5 text-sm text-danger-600">{activityErrorMessage}</p>
			{:else if activities.length === 0}
				<div class="flex flex-col items-center px-6 py-12 text-center">
					<span class="grid size-11 place-items-center rounded-full bg-forest-50 text-forest-600">
						<Icon name="activity" size={20} />
					</span>
					<p class="mt-3 text-sm text-ink-muted">Selle kinnistu tegevusi ei leitud.</p>
				</div>
			{:else}
				<div class="overflow-x-auto">
					<table class="w-full text-left text-sm whitespace-nowrap">
						<thead>
							<tr class="ui-thead-row">
								<th class="ui-th">Kuupäev</th>
								<th class="ui-th">Tüüp</th>
								<th class="ui-th">Kataster</th>
								<th class="ui-th">Eraldis</th>
								<th class="ui-th">Kasutaja</th>
								<th class="ui-th text-right">Kogus</th>
								<th class="ui-th">Staatus</th>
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
									<td class="ui-td text-ink tabular-nums"
										>{activity.cadasterCadastralNumber || '—'}</td
									>
									<td class="ui-td text-ink tabular-nums">{forestStandLabel(activity)}</td>
									<td class="ui-td text-ink">{formatUserName(activity) || '—'}</td>
									<td class="ui-td text-right text-ink tabular-nums"
										>{formatActivityQuantity(activity)}</td
									>
									<td class="ui-td">
										{#if typeof activity.applicationStatus === 'number'}
											<Badge tone={applicationStatusTone(activity.applicationStatus)}>
												{applicationStatusLabel(activity.applicationStatus)}
											</Badge>
										{:else}
											<span class="text-ink-subtle">—</span>
										{/if}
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

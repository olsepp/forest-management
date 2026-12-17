<script lang="ts">
	import { onMount } from 'svelte';
	import { page } from '$app/stores';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import ActivityTypeSelect from '$lib/components/admin/ActivityTypeSelect.svelte';
	import Dropdown from '$lib/components/shared/Dropdown.svelte';
	import Badge from '$lib/components/ui/Badge.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import ConfirmDialog from '$lib/components/ui/ConfirmDialog.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';
	import { activityService } from '$lib/services/activity';
	import { userService } from '$lib/services/user';
	import { user } from '$lib/stores/auth.store';
	import { formatUserName } from '$lib/utils/format-user';
	import type {
		ActivityStatus,
		ActivityDto,
		ActivityTypeListDto,
		ActivityUpdateDto
	} from '$lib/dtos/activity/activity.dto';

	let {
		data
	}: {
		data: {
			activity: ActivityDto | null;
			activityTypes: ActivityTypeListDto[];
		};
	} = $props();

	let activity = $state<ActivityDto | null>(data.activity);
	let isLoading = $derived(!activity);
	let isSaving = $state(false);
	let isEditMode = $state(false);
	let isDeleting = $state(false);
	let isDeleteSubmitting = $state(false);
	let errorMessage = $state('');
	let successMessage = $state('');
	const companyId = $derived($page.params.CompanyId ?? '');

	let form = $state({
		description: '',
		quantity: '',
		unit: '',
		notes: '',
		date: '',
		activityTypeId: '',
		applicationStatus: '' as '' | ActivityStatus
	});

	let userOptions = $state<{ value: string; label: string }[]>([]);
	let isLoadingUsers = $state(false);
	let selectedUserId = $state('');

	let isAdmin = $derived(($user?.role ?? '').toLowerCase() === 'admin');

	onMount(async () => {
		if (!isAdmin) return;
		isLoadingUsers = true;
		try {
			const users = await userService.getAll();
			userOptions = users.map((u) => ({
				value: u.id,
				label: `${u.firstName ?? ''} ${u.lastName ?? ''}`.trim() || u.username || u.email
			}));
		} catch {
			// leave userOptions empty; dropdown shows placeholder
		} finally {
			isLoadingUsers = false;
		}
	});

	$effect(() => {
		if (activity) {
			selectedUserId = activity.userId;
		}
	});

	const unitOptions = [
		{ value: 'm3', label: 'm3' },
		{ value: 'ha', label: 'ha' },
		{ value: 'tk', label: 'tk' },
		{ value: 'h', label: 'h' }
	];

	const statusOptions = [
		{ value: 'Pending', label: 'Ootel' },
		{ value: 'Approved', label: 'Kinnitatud' },
		{ value: 'Rejected', label: 'Tagasi lükatud' }
	];

	function toDateInputValue(value: string): string {
		const date = new Date(value);
		if (Number.isNaN(date.getTime())) return '';
		return date.toISOString().slice(0, 16);
	}

	function fillForm(detail: ActivityDto): void {
		form = {
			description: detail.description ?? '',
			quantity: typeof detail.quantity === 'number' ? String(detail.quantity) : '',
			unit: detail.unit ?? '',
			notes: detail.notes ?? '',
			date: toDateInputValue(detail.date),
			activityTypeId: detail.activityTypeId ?? '',
			applicationStatus: detail.applicationStatus ?? ''
		};
	}

	$effect(() => {
		if (data.activity) {
			activity = data.activity;
		}
	});

	$effect(() => {
		if (activity) {
			fillForm(activity);
		}
	});

	async function saveActivity(event: SubmitEvent) {
		event.preventDefault();
		if (!activity || !isEditMode) return;

		const quantityRaw = String(form.quantity ?? '').trim();
		const quantity = quantityRaw === '' ? 0 : Number(quantityRaw);
		if (!Number.isFinite(quantity)) {
			errorMessage = 'Kogus peab olema korrektne number.';
			return;
		}

		if (!form.description.trim()) {
			errorMessage = 'Kirjeldus on kohustuslik.';
			return;
		}

		if (!form.activityTypeId) {
			errorMessage = 'Tegevuse tüüp on kohustuslik.';
			return;
		}

		const payload: ActivityUpdateDto = {
			id: activity.id,
			description: form.description.trim(),
			quantity,
			unit: form.unit.trim() || null,
			notes: form.notes.trim() || null,
			date: form.date ? new Date(form.date).toISOString() : new Date().toISOString(),
			activityTypeId: form.activityTypeId,
			forestStandId: activity.forestStandId,
			cadasterId: activity.cadasterId,
			applicationStatus: form.applicationStatus || null,
			...(isAdmin && selectedUserId && selectedUserId !== activity.userId
				? { userId: selectedUserId }
				: {})
		};

		isSaving = true;
		errorMessage = '';
		successMessage = '';

		try {
			const updated = await activityService.update(activity.id, payload);
			activity = updated;
			fillForm(updated);
			isEditMode = false;
			successMessage = 'Tegevus uuendati edukalt.';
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
		if (activity) {
			fillForm(activity);
			selectedUserId = activity.userId;
		}
		errorMessage = '';
		isEditMode = false;
	}

	function statusLabel(status: ActivityStatus | null | undefined): string {
		return statusOptions.find((o) => o.value === status)?.label ?? '';
	}

	function statusTone(status: ActivityStatus | null | undefined): 'amber' | 'forest' | 'danger' {
		if (status === 'Approved') return 'forest';
		if (status === 'Rejected') return 'danger';
		return 'amber';
	}

	function formatDateTime(value: string): string {
		const date = new Date(value);
		if (Number.isNaN(date.getTime())) return '—';
		return date.toLocaleString('et-EE', {
			day: '2-digit',
			month: '2-digit',
			year: 'numeric',
			hour: '2-digit',
			minute: '2-digit'
		});
	}

	function startDelete() {
		isDeleting = true;
		errorMessage = '';
		successMessage = '';
	}

	function cancelDelete() {
		isDeleting = false;
	}

	async function confirmDelete() {
		if (!activity) return;

		isDeleteSubmitting = true;
		errorMessage = '';
		successMessage = '';

		try {
			await activityService.delete(activity.id);
			await goto(`${resolve('/admin/[CompanyId]/activity', { CompanyId: companyId })}?deleted=1`);
		} catch {
			errorMessage = 'Tegevuse kustutamine ebaõnnestus.';
			isDeleting = false;
		} finally {
			isDeleteSubmitting = false;
		}
	}
</script>

{#if isLoading}
	<div class="flex items-center gap-3 py-16 text-sm text-ink-muted">
		<span class="size-4 animate-spin rounded-full border-2 border-forest-200 border-t-forest-600"
		></span>
		Laetakse tegevuse detaile...
	</div>
{:else if activity}
	<div class="space-y-6">
		<div>
			<nav class="flex flex-wrap items-center gap-1.5 text-sm text-ink-muted" aria-label="Asukoht">
				<a
					class="font-medium transition-colors hover:text-forest-700"
					href={resolve('/admin/[CompanyId]/activity', { CompanyId: companyId })}>Tegevused</a
				>
				<Icon name="chevron-right" size={14} class="text-ink-subtle" />
				<span class="text-ink">{activity.activityTypeName}</span>
			</nav>

			<header class="mt-3 flex flex-wrap items-start justify-between gap-4">
				<div class="min-w-0">
					<p class="text-xs font-semibold tracking-wider text-forest-600 uppercase">Tegevus</p>
					<h1
						class="mt-1 flex flex-wrap items-center gap-3 text-2xl font-bold tracking-tight text-ink"
					>
						{activity.activityTypeName}
						{#if activity.applicationStatus}
							<Badge tone={statusTone(activity.applicationStatus)} dot>
								{statusLabel(activity.applicationStatus)}
							</Badge>
						{/if}
					</h1>
					<p class="mt-2 text-sm text-ink-muted">
						<span class="tabular-nums">{formatDateTime(activity.date)}</span>
						<span class="mx-1.5 text-line-strong">•</span>
						Logis <span class="font-semibold text-ink">{formatUserName(activity)}</span>
					</p>
				</div>
				<div class="flex flex-wrap gap-2">
					<Button variant="danger" onclick={startDelete} disabled={isSaving || isDeleteSubmitting}>
						<Icon name="trash" size={16} />
						Kustuta
					</Button>
					{#if !isEditMode}
						<Button onclick={startEdit} disabled={isSaving}>Luba muutmine</Button>
					{/if}
				</div>
			</header>
		</div>

		<!-- Where the activity happened and how much -->
		<div class="grid grid-cols-2 gap-4 lg:grid-cols-4">
			<div class="ui-stat">
				<p class="ui-stat-label">Kogus</p>
				<p class="ui-stat-value">
					{typeof activity.quantity === 'number' ? activity.quantity.toLocaleString('et-EE') : '—'}
					{#if activity.unit}<span class="text-base font-semibold text-ink-muted"
							>{activity.unit}</span
						>{/if}
				</p>
			</div>
			<div class="ui-stat min-w-0">
				<p class="ui-stat-label">Kinnistu</p>
				<p class="mt-1.5 truncate text-[0.9375rem] font-semibold">
					{#if activity.landPropertyId}
						<a
							class="text-forest-700 hover:underline"
							href={resolve('/admin/[CompanyId]/landproperty/[LandPropertyId]', {
								CompanyId: companyId,
								LandPropertyId: activity.landPropertyId
							})}>{activity.landPropertyName ?? activity.landPropertyId}</a
						>
					{:else}
						<span class="text-ink-subtle">—</span>
					{/if}
				</p>
			</div>
			<div class="ui-stat">
				<p class="ui-stat-label">Kataster</p>
				<p class="mt-1.5 text-[0.9375rem] font-semibold tabular-nums">
					{#if activity.cadasterId}
						<a
							class="text-forest-700 hover:underline"
							href={resolve('/admin/[CompanyId]/cadaster/[CadasterId]', {
								CompanyId: companyId,
								CadasterId: activity.cadasterId
							})}>{activity.cadasterCadastralNumber ?? activity.cadasterId}</a
						>
					{:else}
						<span class="text-ink-subtle">—</span>
					{/if}
				</p>
			</div>
			<div class="ui-stat">
				<p class="ui-stat-label">Eraldis</p>
				<p class="mt-1.5 text-[0.9375rem] font-semibold tabular-nums">
					{#if activity.forestStandId}
						<a
							class="text-forest-700 hover:underline"
							href={resolve('/admin/[CompanyId]/foreststand/[ForestStandId]', {
								CompanyId: companyId,
								ForestStandId: activity.forestStandId
							})}>Eraldis {activity.forestStandNumber || activity.forestStandId}</a
						>
					{:else}
						<span class="text-ink-subtle">Kogu kataster</span>
					{/if}
				</p>
			</div>
		</div>

		<form
			id="activity-form"
			onsubmit={saveActivity}
			class="ui-card overflow-visible"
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

			<div class="space-y-6 p-5">
				<fieldset>
					<legend class="ui-section-label">Põhiandmed</legend>
					<div class="mt-3 grid gap-4 sm:grid-cols-2 xl:grid-cols-3">
						<div class="ui-field">
							<span class="ui-label">Tegevuse tüüp <span class="text-danger-600">*</span></span>
							<ActivityTypeSelect bind:value={form.activityTypeId} disabled={!isEditMode} />
						</div>
						<label class="ui-field">
							<span class="ui-label">Kuupäev</span>
							<input
								type="datetime-local"
								bind:value={form.date}
								readonly={!isEditMode}
								class="ui-input"
							/>
						</label>
						<div class="ui-field">
							<span class="ui-label">Taotluse staatus</span>
							<Dropdown
								bind:value={form.applicationStatus}
								options={statusOptions}
								disabled={!isEditMode}
								placeholder="—"
							/>
						</div>
						<label class="ui-field">
							<span class="ui-label">Kogus</span>
							<input
								type="number"
								step="any"
								bind:value={form.quantity}
								readonly={!isEditMode}
								class="ui-input"
							/>
						</label>
						<div class="ui-field">
							<span class="ui-label">Ühik</span>
							<Dropdown
								bind:value={form.unit}
								options={unitOptions}
								disabled={!isEditMode}
								placeholder="Vali ühik"
							/>
						</div>
						{#if isEditMode && isAdmin}
							<div class="ui-field">
								<span class="ui-label">Logis kasutaja</span>
								<Dropdown
									bind:value={selectedUserId}
									options={userOptions}
									placeholder={isLoadingUsers ? 'Laadimine...' : 'Vali kasutaja'}
								/>
							</div>
						{/if}
					</div>
				</fieldset>

				<fieldset>
					<legend class="ui-section-label">Kirjeldus ja märkused</legend>
					<div class="mt-3 grid gap-4 lg:grid-cols-2">
						<label class="ui-field">
							<span class="ui-label">Kirjeldus <span class="text-danger-600">*</span></span>
							<textarea
								bind:value={form.description}
								rows="4"
								readonly={!isEditMode}
								class="ui-input h-auto resize-y py-2 leading-relaxed"
							></textarea>
						</label>
						<label class="ui-field">
							<span class="ui-label">Märkused</span>
							<textarea
								bind:value={form.notes}
								rows="4"
								readonly={!isEditMode}
								class="ui-input h-auto resize-y py-2 leading-relaxed"
							></textarea>
						</label>
					</div>
				</fieldset>
			</div>

			{#if errorMessage || successMessage}
				<div class="px-5 pb-4">
					{#if errorMessage}
						<p
							class="flex items-center gap-2 rounded-control bg-danger-50 px-3 py-2 text-sm font-medium text-danger-600"
						>
							<Icon name="alert" size={15} />
							{errorMessage}
						</p>
					{:else}
						<p
							class="flex items-center gap-2 rounded-control bg-forest-50 px-3 py-2 text-sm font-medium text-forest-800"
						>
							<Icon name="check" size={15} />
							{successMessage}
						</p>
					{/if}
				</div>
			{/if}

			{#if isEditMode}
				<div
					class="flex justify-end gap-2 rounded-b-card border-t border-line bg-surface-muted px-5 py-3"
				>
					<Button variant="ghost" onclick={cancelEdit} disabled={isSaving}>Tühista</Button>
					<Button variant="primary" type="submit" disabled={isSaving}>
						{isSaving ? 'Salvestamine...' : 'Salvesta muudatused'}
					</Button>
				</div>
			{/if}
		</form>

		<p class="font-mono text-[0.6875rem] text-ink-subtle">ID: {activity.id}</p>
	</div>

	<ConfirmDialog
		open={isDeleting}
		title="Kustuta tegevus"
		busy={isDeleteSubmitting}
		onconfirm={confirmDelete}
		oncancel={cancelDelete}
	>
		Kas olete kindel, et soovite kustutada tegevuse „{activity.activityTypeName}”? Seda toimingut ei
		saa tagasi võtta.
	</ConfirmDialog>
{/if}

<script lang="ts">
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import ActivityTypeSelect from '$lib/components/admin/ActivityTypeSelect.svelte';
	import Dropdown from '$lib/components/shared/Dropdown.svelte';
	import DatePicker from '$lib/components/DatePicker.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';
	import { activityService } from '$lib/services/activity';
	import { userService } from '$lib/services/user';
	import { user } from '$lib/stores/auth.store';
	import type { ActivityStatus } from '$lib/dtos/activity/activity.dto';

	type Props = {
		companyId?: string;
		cadasterId?: string | null;
		lockCadaster?: boolean;
		forestStandId?: string | null;
		redirectHref?: string;
		submitLabel?: string;
		/** Where the Tühista link goes; no link when omitted. */
		cancelHref?: string;
	};

	let {
		companyId = '',
		cadasterId = null,
		lockCadaster = false,
		forestStandId = null,
		redirectHref = '',
		submitLabel = 'Logi tegevus',
		cancelHref = ''
	}: Props = $props();

	let isSubmitting = $state(false);
	let errorMessage = $state('');
	let successMessage = $state('');

	let description = $state('');
	let quantity = $state('');
	let unit = $state('');
	let notes = $state('');
	let date = $state(new Date().toISOString().slice(0, 10));
	let activityTypeId = $state('');
	let selectedCadasterId = $state('');
	let applicationStatus = $state('');

	let userId = $state('');
	let userOptions = $state<{ value: string; label: string }[]>([]);
	let isLoadingUsers = $state(false);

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
		if (isAdmin && $user && !userId) {
			userId = $user.userId;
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

	$effect(() => {
		if (lockCadaster && cadasterId) {
			selectedCadasterId = cadasterId;
			return;
		}

		if (!lockCadaster && cadasterId && !selectedCadasterId) {
			selectedCadasterId = cadasterId;
		}
	});

	async function submit(event: SubmitEvent) {
		event.preventDefault();
		if (!companyId) return;

		errorMessage = '';
		successMessage = '';

		if (!description.trim()) {
			errorMessage = 'Kirjeldus on kohustuslik.';
			return;
		}

		if (!activityTypeId) {
			errorMessage = 'Tegevuse tüüp on kohustuslik.';
			return;
		}

		const quantityRaw = String(quantity ?? '').trim();
		const quantityNumber = quantityRaw === '' ? 0 : Number(quantityRaw);
		if (!Number.isFinite(quantityNumber)) {
			errorMessage = 'Kogus peab olema number!';
			return;
		}

		const payload = {
			description: description.trim(),
			quantity: quantityNumber,
			unit: unit.trim() || null,
			notes: notes.trim() || null,
			date: date ? new Date(date).toISOString() : new Date().toISOString(),
			activityTypeId,
			cadasterId: selectedCadasterId,
			forestStandId: forestStandId ?? null,
			applicationStatus: (applicationStatus || null) as ActivityStatus | null,
			...(isAdmin && userId ? { userId } : {})
		};

		try {
			isSubmitting = true;
			await activityService.create(payload);
			successMessage = 'Tegevus logiti edukalt.';
			if (redirectHref) {
				await goto(resolve(redirectHref as unknown as '/'));
			}
		} catch (err) {
			const message = err instanceof Error ? err.message : '';
			errorMessage = message.includes('400')
				? 'Valideerimine ebaõnnestus. Kontrollige kohustuslikke välju.'
				: message.includes('401')
					? 'Ligipääs puudub. Logige uuesti sisse.'
					: 'Tegevuse loomine ebaõnnestus.';
			return;
		} finally {
			isSubmitting = false;
		}
	}
</script>

<form id="activity-form" class="ui-card overflow-visible" onsubmit={submit}>
	<div class="space-y-6 p-6">
		<fieldset>
			<legend class="ui-section-label">Põhiandmed</legend>
			<div class="mt-3 grid gap-4 sm:grid-cols-2 xl:grid-cols-3">
				<div class="ui-field">
					<span class="ui-label">Tegevuse tüüp <span class="text-danger-600">*</span></span>
					<ActivityTypeSelect bind:value={activityTypeId} />
				</div>

				<DatePicker label="Kuupäev" bind:value={date} placeholder="Vali kuupäev" />

				<div class="ui-field">
					<span class="ui-label">Taotluse staatus</span>
					<Dropdown bind:value={applicationStatus} options={statusOptions} placeholder="—" />
				</div>

				<label class="ui-field">
					<span class="ui-label">Kogus</span>
					<input type="number" step="any" bind:value={quantity} class="ui-input" />
				</label>

				<div class="ui-field">
					<span class="ui-label">Ühik</span>
					<Dropdown bind:value={unit} options={unitOptions} placeholder="Vali ühik" />
				</div>

				{#if isAdmin}
					<div class="ui-field">
						<span class="ui-label">Logis kasutaja</span>
						<Dropdown
							bind:value={userId}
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
						bind:value={description}
						rows="4"
						required
						placeholder="Mida tehti?"
						class="ui-input h-auto resize-y py-2 leading-relaxed"
					></textarea>
				</label>
				<label class="ui-field">
					<span class="ui-label">Märkused</span>
					<textarea
						bind:value={notes}
						rows="4"
						class="ui-input h-auto resize-y py-2 leading-relaxed"
					></textarea>
				</label>
			</div>
		</fieldset>

		{#if errorMessage}
			<p
				class="flex items-center gap-2 rounded-control bg-danger-50 px-3 py-2 text-sm font-medium text-danger-600"
				role="alert"
			>
				<Icon name="alert" size={15} />
				{errorMessage}
			</p>
		{/if}

		{#if successMessage}
			<p
				class="flex items-center gap-2 rounded-control bg-forest-50 px-3 py-2 text-sm font-medium text-forest-800"
				role="status"
			>
				<Icon name="check" size={15} />
				{successMessage}
			</p>
		{/if}
	</div>

	<div
		class="flex justify-end gap-2 rounded-b-card border-t border-line bg-surface-muted px-6 py-3"
	>
		{#if cancelHref}
			<Button variant="ghost" href={cancelHref}>Tühista</Button>
		{/if}
		<Button variant="primary" type="submit" disabled={isSubmitting}>
			<Icon name="activity" size={16} />
			{isSubmitting ? 'Salvestamine...' : submitLabel}
		</Button>
	</div>
</form>

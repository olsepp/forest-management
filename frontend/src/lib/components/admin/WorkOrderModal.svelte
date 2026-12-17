<script lang="ts">
	import { userService } from '$lib/services/user';
	import ActivityTypeSelect from '$lib/components/admin/ActivityTypeSelect.svelte';
	import Dropdown from '$lib/components/shared/Dropdown.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';
	import { workOrderService } from '$lib/services/workorder.service';
	import type { UserListDto } from '$lib/dtos/user/user.dto';
	import type { WorkOrderDto } from '$lib/dtos/workorder/workorder.dto';

	type Props = {
		open: boolean;
		cadasterId: string;
		forestStandId: string | null;
		workOrder: WorkOrderDto | null;
		onclose: () => void;
		oncreated: () => void;
	};

	let {
		open = false,
		cadasterId,
		forestStandId,
		workOrder = null,
		onclose,
		oncreated
	}: Props = $props();

	let isSubmitting = $state(false);
	let isLoadingUsers = $state(true);
	let errorMessage = $state('');
	let successMessage = $state('');

	let users = $state<UserListDto[]>([]);

	let assignedToId = $state('');
	let activityTypeId = $state('');
	let quantity = $state('');
	let unit = $state('');
	let notes = $state('');

	let userOptions = $derived(
		users.map((u) => ({
			value: u.id,
			label: `${u.firstName ?? ''} ${u.lastName ?? ''}`.trim() || u.username || u.email
		}))
	);

	const unitOptions = [
		{ value: 'm3', label: 'm³' },
		{ value: 'ha', label: 'ha' },
		{ value: 'tk', label: 'tk' },
		{ value: 'h', label: 'h' }
	];

	$effect(() => {
		if (open) {
			loadDropdowns();
		}
	});

	async function loadDropdowns() {
		errorMessage = '';
		successMessage = '';
		isLoadingUsers = true;

		try {
			const userList = await userService.getAll();
			users = userList.filter((u) => u.role !== 'Admin');

			if (workOrder) {
				assignedToId = workOrder.assignedToId ?? '';
				activityTypeId = workOrder.activityTypeId ?? '';
				quantity = workOrder.quantity ? String(workOrder.quantity) : '';
				unit = workOrder.unit ?? '';
				notes = workOrder.notes ?? '';
			}
		} catch {
			errorMessage = 'Andmete laadimine ebaõnnestus.';
		} finally {
			isLoadingUsers = false;
		}
	}

	async function submit(event: SubmitEvent) {
		event.preventDefault();

		errorMessage = '';

		if (!assignedToId) {
			errorMessage = 'Töötaja on kohustuslik.';
			return;
		}
		if (!activityTypeId) {
			errorMessage = 'Tegevuse tüüp on kohustuslik.';
			return;
		}

		const quantityNumber = quantity ? Number(quantity) : 0;
		if (!Number.isFinite(quantityNumber)) {
			errorMessage = 'Kogus peab olema number.';
			return;
		}

		try {
			isSubmitting = true;

			const effectiveCadasterId = workOrder?.cadasterId ?? cadasterId;
			const effectiveForestStandId = workOrder?.forestStandId ?? forestStandId;

			if (workOrder) {
				await workOrderService.update(workOrder.id, {
					id: workOrder.id,
					assignedToId,
					activityTypeId,
					cadasterId: effectiveCadasterId,
					forestStandId: effectiveForestStandId,
					quantity: quantityNumber,
					unit: unit || null,
					notes: notes || null
				});
			} else {
				await workOrderService.create({
					assignedToId,
					activityTypeId,
					cadasterId: effectiveCadasterId,
					forestStandId: effectiveForestStandId,
					quantity: quantityNumber,
					unit: unit || null,
					notes: notes || null
				});
			}
			successMessage = workOrder ? 'Töökäsk uuendatud.' : 'Töökäsk saadeti.';
			oncreated();
			if (workOrder) {
				onclose();
			} else {
				assignedToId = '';
				activityTypeId = '';
				quantity = '';
				unit = '';
				notes = '';
			}
		} catch (err) {
			const message = err instanceof Error ? err.message : '';
			errorMessage = message.includes('400')
				? 'Valideerimine ebaõnnestus. Kontrollige välju.'
				: message.includes('401')
					? 'Ligipääs puudub.'
					: workOrder
						? 'Töökäsu uuendamine ebaõnnestus.'
						: 'Töökäsu loomine ebaõnnestus.';
		} finally {
			isSubmitting = false;
		}
	}

	function handleBackdropClick(event: MouseEvent) {
		if (event.target === event.currentTarget) {
			onclose();
		}
	}

	function handleKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape') {
			onclose();
		}
	}
</script>

<svelte:window onkeydown={handleKeydown} />

{#if open}
	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div
		class="fixed inset-0 z-[1000] flex items-center justify-center bg-forest-950/40 p-4 backdrop-blur-[2px]"
		onclick={handleBackdropClick}
	>
		<div
			class="w-full max-w-xl rounded-card bg-surface shadow-pop"
			role="dialog"
			aria-modal="true"
			aria-labelledby="work-order-title"
		>
			<header class="flex items-start gap-3 border-b border-line px-6 py-4">
				<span
					class="grid size-10 shrink-0 place-items-center rounded-full bg-forest-50 text-forest-700"
				>
					<Icon name={workOrder ? 'pencil' : 'clipboard'} size={18} />
				</span>
				<div class="min-w-0 flex-1">
					<h2 id="work-order-title" class="text-base font-bold text-ink">
						{workOrder ? 'Muuda töökäsku' : 'Saada töökäsk'}
					</h2>
					<p class="mt-0.5 text-sm text-ink-muted">
						{workOrder ? 'Muuda töötajale saadetud ülesannet.' : 'Määra töötajale uus ülesanne.'}
					</p>
				</div>
				<Button variant="ghost" size="sm" iconOnly onclick={onclose} aria-label="Sulge">
					<Icon name="x" size={18} />
				</Button>
			</header>

			<form onsubmit={submit}>
				<div class="grid gap-4 px-6 py-5 sm:grid-cols-2">
					<div class="ui-field">
						<span class="ui-label">Töötaja <span class="text-danger-600">*</span></span>
						<Dropdown
							bind:value={assignedToId}
							options={userOptions}
							disabled={isLoadingUsers || isSubmitting}
							placeholder={isLoadingUsers ? 'Laadimine...' : 'Vali töötaja'}
						/>
					</div>

					<div class="ui-field">
						<span class="ui-label">Tegevuse tüüp <span class="text-danger-600">*</span></span>
						<ActivityTypeSelect
							bind:value={activityTypeId}
							disabled={isLoadingUsers || isSubmitting}
						/>
					</div>

					<label class="ui-field">
						<span class="ui-label">Kogus</span>
						<input
							type="number"
							step="any"
							bind:value={quantity}
							disabled={isSubmitting}
							class="ui-input"
						/>
					</label>

					<div class="ui-field">
						<span class="ui-label">Ühik</span>
						<Dropdown
							bind:value={unit}
							options={unitOptions}
							disabled={isSubmitting}
							placeholder="Vali ühik"
						/>
					</div>

					<label class="ui-field sm:col-span-2">
						<span class="ui-label">Märkused</span>
						<textarea
							bind:value={notes}
							rows="3"
							disabled={isSubmitting}
							class="ui-input h-auto resize-y py-2 leading-relaxed"
						></textarea>
					</label>

					{#if errorMessage}
						<p
							class="flex items-center gap-2 rounded-control bg-danger-50 px-3 py-2 text-sm font-medium text-danger-600 sm:col-span-2"
						>
							<Icon name="alert" size={15} />
							{errorMessage}
						</p>
					{/if}

					{#if successMessage}
						<p
							class="flex items-center gap-2 rounded-control bg-forest-50 px-3 py-2 text-sm font-medium text-forest-800 sm:col-span-2"
						>
							<Icon name="check" size={15} />
							{successMessage}
						</p>
					{/if}
				</div>

				<div
					class="flex justify-end gap-2 rounded-b-card border-t border-line bg-surface-muted px-6 py-3"
				>
					<Button variant="ghost" onclick={onclose} disabled={isSubmitting}>Tühista</Button>
					<Button variant="primary" type="submit" disabled={isSubmitting || isLoadingUsers}>
						{#if !workOrder}<Icon name="arrow-right" size={15} />{/if}
						{isSubmitting
							? workOrder
								? 'Salvestamine...'
								: 'Saatmine...'
							: workOrder
								? 'Salvesta'
								: 'Saada'}
					</Button>
				</div>
			</form>
		</div>
	</div>
{/if}

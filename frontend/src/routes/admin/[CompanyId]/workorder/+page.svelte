<script lang="ts">
	import { page } from '$app/stores';
	import { onMount } from 'svelte';
	import { workOrderService } from '$lib/services/workorder.service';
	import { formatUserName } from '$lib/utils/format-user';
	import type { WorkOrderDto } from '$lib/dtos/workorder/workorder.dto';
	import WorkOrderModal from '$lib/components/admin/WorkOrderModal.svelte';
	import Badge from '$lib/components/ui/Badge.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import ConfirmDialog from '$lib/components/ui/ConfirmDialog.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';

	const companyId = $derived($page.params.CompanyId ?? '');

	let workOrders = $state<WorkOrderDto[]>([]);
	let isLoading = $state(true);
	let errorMessage = $state('');

	let statusFilter = $state('');
	let isDeleting = $state(false);
	let deleteTargetId = $state<string | null>(null);
	let isDeleteSubmitting = $state(false);
	let showWorkOrderModal = $state(false);
	let editingWorkOrder = $state<WorkOrderDto | null>(null);

	let filteredOrders = $derived(
		statusFilter ? workOrders.filter((w) => w.status.toString() === statusFilter) : workOrders
	);

	function formatDate(value: string): string {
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

	function formatQuantity(quantity: number, unit: string | null): string {
		const q = Number.isFinite(quantity) ? quantity : 0;
		return unit ? `${q} ${unit}` : String(q);
	}

	function statusLabel(status: string): string {
		return status === 'Sent' ? 'Saadetud' : 'Tehtud';
	}

	function statusTone(status: string): 'amber' | 'forest' {
		return status === 'Sent' ? 'amber' : 'forest';
	}

	const statusFilters = [
		{ value: '', label: 'Kõik' },
		{ value: 'Sent', label: 'Saadetud' },
		{ value: 'Completed', label: 'Tehtud' }
	];

	function countByStatus(value: string): number {
		return value
			? workOrders.filter((w) => w.status.toString() === value).length
			: workOrders.length;
	}

	function forestStandLabel(item: WorkOrderDto): string {
		if (item.forestStandNumber != null && item.forestStandNumber > 0) {
			return String(item.forestStandNumber);
		}
		return '—';
	}

	function startDelete(id: string) {
		deleteTargetId = id;
		isDeleting = true;
		errorMessage = '';
	}

	function cancelDelete() {
		isDeleting = false;
		deleteTargetId = null;
	}

	async function confirmDelete() {
		if (!deleteTargetId) return;
		isDeleteSubmitting = true;
		errorMessage = '';
		try {
			await workOrderService.delete(deleteTargetId);
			workOrders = workOrders.filter((w) => w.id !== deleteTargetId);
			isDeleting = false;
			deleteTargetId = null;
		} catch {
			errorMessage = 'Kustutamine ebaõnnestus.';
		} finally {
			isDeleteSubmitting = false;
		}
	}

	onMount(async () => {
		try {
			workOrders = await workOrderService.getByCompany(companyId);
		} catch {
			errorMessage = 'Töökäskude laadimine ebaõnnestus.';
		} finally {
			isLoading = false;
		}
	});
</script>

<div class="space-y-6">
	<header>
		<h1 class="text-2xl font-bold tracking-tight text-ink">Töökäsud</h1>
		<p class="mt-1 text-sm text-ink-muted">
			Töötajatele saadetud tööülesanded. Uue töökäsu saad saata katastri või eraldise lehelt.
		</p>
	</header>

	{#if errorMessage}
		<p
			class="flex items-center gap-2 rounded-control bg-danger-50 px-4 py-3 text-sm font-medium text-danger-600"
		>
			<Icon name="alert" size={16} />
			{errorMessage}
		</p>
	{/if}

	<section class="ui-card">
		<div class="flex flex-wrap items-center gap-3 border-b border-line p-4">
			<div
				class="inline-flex rounded-control bg-surface-muted p-1 ring-1 ring-line ring-inset"
				role="tablist"
				aria-label="Filtreeri staatuse järgi"
			>
				{#each statusFilters as filter (filter.value)}
					{@const active = statusFilter === filter.value}
					<button
						type="button"
						role="tab"
						aria-selected={active}
						onclick={() => (statusFilter = filter.value)}
						class="inline-flex h-8 items-center gap-2 rounded-lg px-3 text-sm font-semibold transition-colors {active
							? 'bg-surface text-ink shadow-sm ring-1 ring-line'
							: 'text-ink-muted hover:text-ink'}"
					>
						{filter.label}
						{#if !isLoading}
							<span
								class="rounded-full px-1.5 text-xs tabular-nums {active
									? 'bg-forest-100 text-forest-800'
									: 'bg-line text-ink-muted'}">{countByStatus(filter.value)}</span
							>
						{/if}
					</button>
				{/each}
			</div>
		</div>

		{#if isLoading}
			<div class="flex items-center justify-center gap-3 py-16 text-sm text-ink-muted">
				<span
					class="size-4 animate-spin rounded-full border-2 border-forest-200 border-t-forest-600"
				></span>
				Laadimine...
			</div>
		{:else if workOrders.length === 0 || filteredOrders.length === 0}
			<div class="flex flex-col items-center px-6 py-14 text-center">
				<span class="grid size-11 place-items-center rounded-full bg-forest-50 text-forest-600">
					<Icon name="clipboard" size={20} />
				</span>
				<p class="mt-3 font-semibold text-ink">Töökäske ei leitud</p>
				{#if workOrders.length > 0}
					<p class="mt-1 text-sm text-ink-muted">Selle staatusega töökäske pole.</p>
				{/if}
			</div>
		{:else}
			<div class="overflow-x-auto">
				<table class="w-full text-left text-sm whitespace-nowrap">
					<thead>
						<tr class="ui-thead-row">
							<th class="ui-th">Töötaja</th>
							<th class="ui-th">Tüüp</th>
							<th class="ui-th">Kataster</th>
							<th class="ui-th">Eraldis</th>
							<th class="ui-th text-right">Kogus</th>
							<th class="ui-th">Staatus</th>
							<th class="ui-th">Loodud</th>
							<th class="ui-th"><span class="sr-only">Toimingud</span></th>
						</tr>
					</thead>
					<tbody class="divide-y divide-line">
						{#each filteredOrders as item, i (item.id)}
							<tr
								class="transition-colors hover:bg-forest-100/60 {i % 2 === 1
									? 'bg-surface-stripe'
									: ''}"
							>
								<td class="ui-td font-semibold text-ink"
									>{formatUserName({
										userFirstName: item.assignedToUserFirstName,
										userLastName: item.assignedToUserLastName,
										userName: item.assignedToUserName
									})}</td
								>
								<td class="ui-td text-ink">{item.activityTypeName}</td>
								<td class="ui-td text-ink tabular-nums">{item.cadasterCadastralNumber}</td>
								<td class="ui-td text-ink tabular-nums">{forestStandLabel(item)}</td>
								<td class="ui-td text-right text-ink tabular-nums"
									>{formatQuantity(item.quantity, item.unit)}</td
								>
								<td class="ui-td">
									<Badge tone={statusTone(item.status)} dot>{statusLabel(item.status)}</Badge>
								</td>
								<td class="ui-td text-ink-muted tabular-nums">{formatDate(item.createdAt)}</td>
								<td class="ui-td py-2">
									<div class="flex justify-end gap-1">
										<Button
											variant="ghost"
											size="sm"
											iconOnly
											onclick={() => {
												editingWorkOrder = item;
												showWorkOrderModal = true;
											}}
											disabled={isDeleteSubmitting}
											aria-label="Muuda töökäsku"
											title="Muuda"
										>
											<Icon name="pencil" size={15} />
										</Button>
										<Button
											variant="ghost-danger"
											size="sm"
											iconOnly
											onclick={() => startDelete(item.id)}
											disabled={isDeleteSubmitting}
											aria-label="Kustuta töökäsk"
											title="Kustuta"
										>
											<Icon name="trash" size={15} />
										</Button>
									</div>
								</td>
							</tr>
						{/each}
					</tbody>
				</table>
			</div>
		{/if}
	</section>

	<ConfirmDialog
		open={isDeleting}
		title="Kustuta töökäsk"
		busy={isDeleteSubmitting}
		onconfirm={confirmDelete}
		oncancel={cancelDelete}
	>
		Kas olete kindel, et soovite selle töökäsu kustutada? Seda toimingut ei saa tagasi võtta.
	</ConfirmDialog>
</div>

<WorkOrderModal
	open={showWorkOrderModal}
	cadasterId={editingWorkOrder?.cadasterId ?? ''}
	forestStandId={editingWorkOrder?.forestStandId ?? null}
	workOrder={editingWorkOrder}
	onclose={() => {
		showWorkOrderModal = false;
		editingWorkOrder = null;
	}}
	oncreated={async () => {
		workOrders = await workOrderService.getByCompany(companyId);
	}}
/>

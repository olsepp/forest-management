<script lang="ts">
	import { page } from '$app/stores';
	import { resolve } from '$app/paths';
	import { goto } from '$app/navigation';
	import type { ActivityDto } from '$lib/dtos/activity/activity.dto';
	import DatePicker from '$lib/components/DatePicker.svelte';
	import Dropdown from '$lib/components/shared/Dropdown.svelte';
	import ToastMessage from '$lib/components/shared/ToastMessage.svelte';
	import Badge from '$lib/components/ui/Badge.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';
	import Pagination from '$lib/components/ui/Pagination.svelte';
	import { activityService } from '$lib/services/activity';
	import { formatUserName } from '$lib/utils/format-user';

	let {
		data
	}: {
		data: {
			activities: ActivityDto[];
			total: number;
			skip: number;
			take: number;
			activityTypes: { id: string; activityTypeName: string }[];
			users: { id: string; firstName?: string; lastName?: string }[];
		};
	} = $props();

	const companyId = $derived($page.params.CompanyId ?? '');
	let expandedActivityIds = $state<string[]>([]);
	let formStartDate = $state('');
	let formEndDate = $state('');
	let formActivityTypeId = $state('');
	let formUserId = $state('');
	let isExporting = $state(false);

	let activityTypeOptions = $derived([
		{ value: '', label: 'Kõik tegevuse tüübid' },
		...data.activityTypes.map((t) => ({ value: t.id, label: t.activityTypeName }))
	]);

	let userOptions = $derived([
		{ value: '', label: 'Kõik kasutajad' },
		...data.users.map((u) => ({
			value: u.id,
			label: `${u.firstName ?? ''} ${u.lastName ?? ''}`.trim() || '—'
		}))
	]);

	let total = $derived(data.total ?? 0);
	let skip = $derived(data.skip ?? 0);
	let take = $derived(data.take ?? 20);
	let totalPages = $derived(Math.ceil(total / take));
	let currentPage = $derived(Math.floor(skip / take) + 1);

	// Initialize form values from URL params
	if ($page.url.searchParams.get('startDate')) {
		formStartDate = $page.url.searchParams.get('startDate')?.split('T')[0] ?? '';
	}
	if ($page.url.searchParams.get('endDate')) {
		formEndDate = $page.url.searchParams.get('endDate')?.split('T')[0] ?? '';
	}
	if ($page.url.searchParams.get('activityTypeId')) {
		formActivityTypeId = $page.url.searchParams.get('activityTypeId') ?? '';
	}
	if ($page.url.searchParams.get('userId')) {
		formUserId = $page.url.searchParams.get('userId') ?? '';
	}

	function isExpanded(activityId: string): boolean {
		return expandedActivityIds.includes(activityId);
	}

	function toggleExpand(activityId: string): void {
		if (isExpanded(activityId)) {
			expandedActivityIds = expandedActivityIds.filter((id) => id !== activityId);
			return;
		}

		expandedActivityIds = [...expandedActivityIds, activityId];
	}

	function formatDate(value: string): string {
		const date = new Date(value);
		if (Number.isNaN(date.getTime())) return '—';
		return date.toLocaleString();
	}

	function formatQuantity(item: ActivityDto): string {
		const quantity =
			typeof item.quantity === 'number' && Number.isFinite(item.quantity) ? item.quantity : 0;
		return item.unit ? `${quantity} ${item.unit}` : String(quantity);
	}

	function cadasterLabel(item: ActivityDto): string {
		return item.cadasterCadastralNumber || '—';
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

	function applicationStatusLabel(status: string | null): string {
		if (status === null) return '—';
		if (status === 'Pending') return 'Ootel';
		if (status === 'Approved') return 'Kinnitatud';
		if (status === 'Rejected') return 'Tagasi lükatud';
		return String(status);
	}

	function applicationStatusTone(status: string | null): 'amber' | 'forest' | 'danger' | 'neutral' {
		if (status === 'Pending') return 'amber';
		if (status === 'Approved') return 'forest';
		if (status === 'Rejected') return 'danger';
		return 'neutral';
	}

	// Filters as applied in the URL (what the table currently shows)
	let hasAppliedFilters = $derived(
		['startDate', 'endDate', 'activityTypeId', 'userId'].some((key) =>
			Boolean($page.url.searchParams.get(key))
		)
	);

	let showDeletedToast = $state($page.url.searchParams.get('deleted') === '1');

	function dismissDeletedToast() {
		showDeletedToast = false;
		const url = new URL($page.url);
		url.searchParams.delete('deleted');
		if (typeof window !== 'undefined') {
			window.history.replaceState(window.history.state, '', url.toString());
		}
	}

	function goToPage(p: number) {
		const url = new URL($page.url);
		url.searchParams.set('skip', String((p - 1) * take));
		url.searchParams.set('take', String(take));
		goto(url.toString(), { replaceState: true });
	}

	function handleSubmit() {
		const url = new URL($page.url);
		if (formStartDate) {
			url.searchParams.set('startDate', formStartDate);
		} else {
			url.searchParams.delete('startDate');
		}
		if (formEndDate) {
			url.searchParams.set('endDate', `${formEndDate}T23:59:59.999`);
		} else {
			url.searchParams.delete('endDate');
		}
		if (formActivityTypeId) {
			url.searchParams.set('activityTypeId', formActivityTypeId);
		} else {
			url.searchParams.delete('activityTypeId');
		}
		if (formUserId) {
			url.searchParams.set('userId', formUserId);
		} else {
			url.searchParams.delete('userId');
		}
		url.searchParams.set('skip', '0');
		goto(url.toString(), { replaceState: true });
	}

	function handleReset() {
		formStartDate = '';
		formEndDate = '';
		formActivityTypeId = '';
		formUserId = '';
		const url = new URL($page.url);
		url.searchParams.delete('startDate');
		url.searchParams.delete('endDate');
		url.searchParams.delete('activityTypeId');
		url.searchParams.delete('userId');
		url.searchParams.set('skip', '0');
		goto(url.pathname + url.search, { replaceState: true });
	}

	async function handleExport() {
		if (!companyId) return;

		isExporting = true;
		try {
			const blob = await activityService.exportToExcel(
				companyId,
				formStartDate || undefined,
				formEndDate ? `${formEndDate}T23:59:59.999` : undefined,
				formActivityTypeId || undefined,
				formUserId || undefined
			);
			const url = window.URL.createObjectURL(blob);
			const a = document.createElement('a');
			a.href = url;
			const now = new Date();
			const dateStr = now.toISOString().split('T')[0];
			a.download = `tegevused_${dateStr}.xlsx`;
			document.body.appendChild(a);
			a.click();
			a.remove();
			window.URL.revokeObjectURL(url);
		} catch (error) {
			console.error('Failed to export activities:', error);
		} finally {
			isExporting = false;
		}
	}
</script>

<ToastMessage
	message="Tegevus kustutati edukalt."
	variant="success"
	visible={showDeletedToast}
	autoDismissMs={5000}
	closeable={true}
	onclose={dismissDeletedToast}
/>

<div class="space-y-6">
	<header class="flex flex-wrap items-end justify-between gap-4">
		<div>
			<h1 class="text-2xl font-bold tracking-tight text-ink">Tegevused</h1>
			<p class="mt-1 text-sm text-ink-muted">
				{#if hasAppliedFilters}
					<span class="font-semibold text-ink tabular-nums">{total}</span> tegevust vastab filtritele
				{:else}
					Kokku <span class="font-semibold text-ink tabular-nums">{total}</span> tegevust
				{/if}
			</p>
		</div>
		<Button disabled={isExporting} onclick={handleExport}>
			<Icon name="download" size={16} />
			{isExporting ? 'Töötlemisel...' : 'Lae alla (Excel)'}
		</Button>
	</header>

	<section class="ui-card overflow-visible">
		<!-- Filters -->
		<div
			class="grid items-end gap-3 border-b border-line p-4 sm:grid-cols-2 xl:grid-cols-[repeat(4,minmax(0,1fr))_auto]"
		>
			<DatePicker label="Alates" bind:value={formStartDate} placeholder="Vali alguskuupäev" />
			<DatePicker label="Kuni" bind:value={formEndDate} placeholder="Vali lõppkuupäev" />
			<div class="ui-field">
				<span class="ui-label">Tegevuse tüüp</span>
				<Dropdown
					bind:value={formActivityTypeId}
					options={activityTypeOptions}
					placeholder="Kõik tegevuse tüübid"
				/>
			</div>
			<div class="ui-field">
				<span class="ui-label">Kasutaja</span>
				<Dropdown bind:value={formUserId} options={userOptions} placeholder="Kõik kasutajad" />
			</div>
			<div class="flex gap-2">
				<Button variant="primary" onclick={handleSubmit}>
					<Icon name="search" size={16} />
					Filtreeri
				</Button>
				<Button variant="ghost" onclick={handleReset}>Lähtesta</Button>
			</div>
		</div>

		{#if data.activities.length === 0}
			<div class="flex flex-col items-center px-6 py-14 text-center">
				<span class="grid size-11 place-items-center rounded-full bg-forest-50 text-forest-600">
					<Icon name="activity" size={20} />
				</span>
				<p class="mt-3 font-semibold text-ink">Tegevusi ei leitud</p>
				{#if hasAppliedFilters}
					<p class="mt-1 text-sm text-ink-muted">Proovi filtreid muuta või lähtestada.</p>
					<Button size="sm" class="mt-4" onclick={handleReset}>Lähtesta filtrid</Button>
				{/if}
			</div>
		{:else}
			<div class="overflow-x-auto">
				<table class="w-full min-w-[56rem] text-left text-sm">
					<thead>
						<tr class="ui-thead-row">
							<th class="ui-th">Kuupäev</th>
							<th class="ui-th">Tüüp</th>
							<th class="ui-th">Kinnistu</th>
							<th class="ui-th">Kataster</th>
							<th class="ui-th">Eraldis</th>
							<th class="ui-th">Kasutaja</th>
							<th class="ui-th w-16"><span class="sr-only">Toimingud</span></th>
						</tr>
					</thead>
					<tbody class="divide-y divide-line">
						{#each data.activities as item, i (item.id)}
							{@const expanded = isExpanded(item.id)}
							<tr
								class="transition-colors hover:bg-forest-100/60 {expanded
									? 'bg-forest-100/60'
									: i % 2 === 1
										? 'bg-surface-stripe'
										: ''}"
							>
								<td class="ui-td whitespace-nowrap text-ink tabular-nums"
									>{formatDate(item.date)}</td
								>
								<td class="ui-td font-semibold text-ink">{item.activityTypeName}</td>
								<td class="ui-td text-ink">{item.landPropertyName || '—'}</td>
								<td class="ui-td whitespace-nowrap text-ink tabular-nums">{cadasterLabel(item)}</td>
								<td class="ui-td text-ink tabular-nums">{forestStandLabel(item)}</td>
								<td class="ui-td text-ink">{formatUserName(item)}</td>
								<td class="ui-td py-2 text-right">
									<Button
										variant="ghost"
										size="sm"
										iconOnly
										onclick={() => toggleExpand(item.id)}
										aria-label={expanded ? 'Peida tegevuse detailid' : 'Näita tegevuse detaile'}
										aria-expanded={expanded}
									>
										<Icon
											name="chevron-down"
											size={18}
											class="transition-transform duration-200 {expanded ? 'rotate-180' : ''}"
										/>
									</Button>
								</td>
							</tr>
							{#if expanded}
								<tr class="bg-forest-100/60">
									<td colspan="7" class="px-4 pt-1 pb-4">
										<div class="rounded-xl border border-line bg-surface p-5">
											<div class="flex flex-wrap items-start justify-between gap-4">
												<dl
													class="grid flex-1 grid-cols-[repeat(auto-fill,minmax(11rem,1fr))] gap-x-6 gap-y-4"
												>
													<div>
														<dt class="ui-dt">Kuupäev</dt>
														<dd class="ui-dd tabular-nums">{formatDate(item.date)}</dd>
													</div>
													<div>
														<dt class="ui-dt">Tegevuse tüüp</dt>
														<dd class="ui-dd">{item.activityTypeName}</dd>
													</div>
													<div>
														<dt class="ui-dt">Kinnistu</dt>
														<dd class="ui-dd">{item.landPropertyName || '—'}</dd>
													</div>
													<div>
														<dt class="ui-dt">Kataster</dt>
														<dd class="ui-dd tabular-nums">{cadasterLabel(item)}</dd>
													</div>
													<div>
														<dt class="ui-dt">Eraldis</dt>
														<dd class="ui-dd tabular-nums">{forestStandLabel(item)}</dd>
													</div>
													<div>
														<dt class="ui-dt">Kasutaja</dt>
														<dd class="ui-dd">{formatUserName(item)}</dd>
													</div>
													<div>
														<dt class="ui-dt">Kogus</dt>
														<dd class="ui-dd tabular-nums">{formatQuantity(item)}</dd>
													</div>
													<div>
														<dt class="ui-dt">Ühik</dt>
														<dd class="ui-dd">{item.unit || '—'}</dd>
													</div>
													<div>
														<dt class="ui-dt">Staatus</dt>
														<dd class="ui-dd">
															{#if item.applicationStatus}
																<Badge tone={applicationStatusTone(item.applicationStatus)}>
																	{applicationStatusLabel(item.applicationStatus)}
																</Badge>
															{:else}
																—
															{/if}
														</dd>
													</div>
													<div class="col-span-full">
														<dt class="ui-dt">Kirjeldus</dt>
														<dd class="ui-dd font-normal whitespace-pre-line">
															{item.description || '—'}
														</dd>
													</div>
												</dl>
												<Button
													variant="primary"
													size="sm"
													href={resolve('/admin/[CompanyId]/activity/[ActivityId]', {
														CompanyId: companyId,
														ActivityId: item.id
													})}
												>
													Ava tegevus
													<Icon name="arrow-right" size={15} />
												</Button>
											</div>
											<p
												class="mt-4 border-t border-line pt-3 font-mono text-[0.6875rem] text-ink-subtle"
											>
												ID: {item.id}
											</p>
										</div>
									</td>
								</tr>
							{/if}
						{/each}
					</tbody>
				</table>
			</div>

			<div class="flex flex-wrap items-center justify-between gap-3 border-t border-line px-4 py-3">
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
	</section>
</div>

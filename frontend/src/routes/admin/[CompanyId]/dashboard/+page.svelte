<script lang="ts">
	import { page } from '$app/stores';
	import { resolve } from '$app/paths';
	import type { CompanyDto } from '$lib/dtos/company/company.dto';
	import type { ActivityDto } from '$lib/dtos/activity/activity.dto';
	import { formatUserName } from '$lib/utils/format-user';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon, { type IconName } from '$lib/components/ui/Icon.svelte';

	interface ActivityCountByDay {
		date: string;
		count: number;
	}

	interface DashboardSummary {
		totalProperties: number;
		totalActiveProperties: number;
		totalCadasters: number;
		activityCountsByDay: ActivityCountByDay[];
		recentActivities: ActivityDto[];
	}

	let {
		data
	}: {
		data: {
			company: CompanyDto | null;
			summary: DashboardSummary | null;
		};
	} = $props();

	let company = $derived(data.company);
	let summary = $derived(data.summary);
	let isLoading = $derived(!company);

	let totalProperties = $derived(summary?.totalProperties ?? 0);
	let totalActiveProperties = $derived(summary?.totalActiveProperties ?? 0);
	let totalCadasters = $derived(summary?.totalCadasters ?? 0);
	let recentActivities = $derived(summary?.recentActivities ?? []);
	let activityCountsByDay = $derived(summary?.activityCountsByDay ?? []);

	const companyId = $derived($page.params.CompanyId ?? '');

	const chartWidth = 880;
	const chartHeight = 230;
	const chartPadding = { top: 16, right: 16, bottom: 30, left: 36 };
	const innerWidth = chartWidth - chartPadding.left - chartPadding.right;
	const innerHeight = chartHeight - chartPadding.top - chartPadding.bottom;
	const baselineY = chartHeight - chartPadding.bottom;

	function dayKey(date: Date): string {
		const year = date.getFullYear();
		const month = String(date.getMonth() + 1).padStart(2, '0');
		const day = String(date.getDate()).padStart(2, '0');
		return `${year}-${month}-${day}`;
	}

	function last30DayKeys(): string[] {
		const keys: string[] = [];
		const millisecondsPerDay = 24 * 60 * 60 * 1000;
		const now = new Date();
		const todayStartTimestamp = new Date(
			now.getFullYear(),
			now.getMonth(),
			now.getDate()
		).getTime();

		for (let offset = 29; offset >= 0; offset -= 1) {
			const d = new Date(todayStartTimestamp - offset * millisecondsPerDay);
			keys.push(dayKey(d));
		}

		return keys;
	}

	function shortLabel(isoDate: string): string {
		const d = new Date(`${isoDate}T00:00:00`);
		return d.toLocaleDateString('et-EE', { day: 'numeric', month: 'short' });
	}

	function longLabel(isoDate: string): string {
		const d = new Date(`${isoDate}T00:00:00`);
		return d.toLocaleDateString('et-EE', { weekday: 'short', day: 'numeric', month: 'long' });
	}

	function formatDateTime(value: string): string {
		const date = new Date(value);
		if (Number.isNaN(date.getTime())) return '—';
		return date.toLocaleString();
	}

	// One entry per day for the last 30 days; days missing from the API count as 0.
	let dailyCounts = $derived.by(() => {
		const countsMap: Record<string, number> = {};
		for (const item of activityCountsByDay) countsMap[item.date] = item.count;
		return last30DayKeys().map((key) => ({ key, count: countsMap[key] || 0 }));
	});

	let totalLast30Days = $derived(dailyCounts.reduce((sum, d) => sum + d.count, 0));
	let maxDailyActivityCount = $derived(Math.max(...dailyCounts.map((d) => d.count), 0));

	// Y axis: up to 4 clean integer steps above zero.
	let yStep = $derived(Math.max(1, Math.ceil(maxDailyActivityCount / 4)));
	let yMax = $derived(yStep * Math.max(1, Math.ceil(maxDailyActivityCount / yStep)));
	let yTicks = $derived(Array.from({ length: yMax / yStep + 1 }, (_, i) => i * yStep));

	function xFor(index: number): number {
		return chartPadding.left + (index / (dailyCounts.length - 1)) * innerWidth;
	}

	function yFor(count: number): number {
		return chartPadding.top + (1 - count / yMax) * innerHeight;
	}

	let points = $derived(
		dailyCounts.map((d, index) => ({ ...d, x: xFor(index), y: yFor(d.count) }))
	);
	let linePath = $derived(points.map((p, i) => `${i === 0 ? 'M' : 'L'}${p.x},${p.y}`).join(' '));
	let areaPath = $derived(
		points.length
			? `${linePath} L${points[points.length - 1].x},${baselineY} L${points[0].x},${baselineY} Z`
			: ''
	);

	// Hover / keyboard readout
	let activeIndex = $state<number | null>(null);
	let activePoint = $derived(activeIndex === null ? null : points[activeIndex]);
	let chartEl = $state<SVGSVGElement>();

	function handlePointerMove(event: PointerEvent) {
		if (!chartEl) return;
		const rect = chartEl.getBoundingClientRect();
		const x = ((event.clientX - rect.left) / rect.width) * chartWidth;
		const ratio = (x - chartPadding.left) / innerWidth;
		activeIndex = Math.min(points.length - 1, Math.max(0, Math.round(ratio * (points.length - 1))));
	}

	function handleKeydown(event: KeyboardEvent) {
		if (event.key !== 'ArrowLeft' && event.key !== 'ArrowRight') return;
		event.preventDefault();
		const start = activeIndex ?? points.length - 1;
		const delta = event.key === 'ArrowLeft' ? -1 : 1;
		activeIndex = Math.min(points.length - 1, Math.max(0, start + delta));
	}

	type StatTile = { label: string; value: number; icon: IconName };
	let stats = $derived<StatTile[]>([
		{ label: 'Kinnistuid kokku', value: totalProperties, icon: 'map' },
		{ label: 'Aktiivseid kinnistuid', value: totalActiveProperties, icon: 'check' },
		{ label: 'Katastreid kokku', value: totalCadasters, icon: 'dashboard' },
		{ label: 'Tegevusi (30 päeva)', value: totalLast30Days, icon: 'activity' }
	]);
</script>

<div class="space-y-6">
	<header>
		<h1 class="text-2xl font-bold tracking-tight text-ink">Ettevõtte töölaud</h1>
		<p class="mt-1 text-sm text-ink-muted">
			{#if company}
				Ülevaade ettevõttele <span class="font-semibold text-ink">{company.name}</span>
			{:else}
				Ülevaade
			{/if}
		</p>
	</header>

	{#if isLoading}
		<div class="flex items-center gap-3 py-16 text-sm text-ink-muted">
			<span class="size-4 animate-spin rounded-full border-2 border-forest-200 border-t-forest-600"
			></span>
			Laadakse töölauda...
		</div>
	{:else}
		<div class="grid grid-cols-2 gap-4 xl:grid-cols-4">
			{#each stats as stat (stat.label)}
				<div class="ui-stat flex items-start justify-between gap-3">
					<div>
						<p class="ui-stat-label">{stat.label}</p>
						<p class="ui-stat-value text-[1.75rem]!">{stat.value.toLocaleString('et-EE')}</p>
					</div>
					<span class="grid size-9 place-items-center rounded-lg bg-forest-50 text-forest-600">
						<Icon name={stat.icon} size={18} />
					</span>
				</div>
			{/each}
		</div>

		<!-- Activity trend -->
		<section class="ui-card">
			<div class="ui-card-title flex flex-wrap items-baseline justify-between gap-2">
				<h2>Tegevuste trend <span class="font-medium text-ink-muted">· viimased 30 päeva</span></h2>
				<p class="text-xs font-medium text-ink-muted tabular-nums">
					Kokku {totalLast30Days} · maks {maxDailyActivityCount} päevas
				</p>
			</div>

			<!-- Arrow keys / pointer step through the days, so the plot behaves as a slider -->
			<div
				class="relative mx-3 mt-3 mb-2 touch-none rounded-lg outline-none focus-visible:ring-3 focus-visible:ring-forest-500/30"
				role="slider"
				tabindex="0"
				aria-label="Tegevuste arv päevas viimase 30 päeva jooksul"
				aria-valuemin={1}
				aria-valuemax={points.length}
				aria-valuenow={(activeIndex ?? points.length - 1) + 1}
				aria-valuetext={`${longLabel(points[activeIndex ?? points.length - 1]?.key ?? '')}: ${points[activeIndex ?? points.length - 1]?.count ?? 0} tegevust`}
				onpointermove={handlePointerMove}
				onpointerleave={() => (activeIndex = null)}
				onkeydown={handleKeydown}
				onblur={() => (activeIndex = null)}
			>
				<svg
					bind:this={chartEl}
					viewBox={`0 0 ${chartWidth} ${chartHeight}`}
					class="block h-auto w-full"
					role="img"
					aria-label={`Tegevuste trend, kokku ${totalLast30Days} tegevust`}
				>
					<!-- Gridlines + y labels -->
					{#each yTicks as tick (tick)}
						<line
							x1={chartPadding.left}
							x2={chartWidth - chartPadding.right}
							y1={yFor(tick)}
							y2={yFor(tick)}
							stroke="var(--line)"
							stroke-width="1"
						/>
						<text
							x={chartPadding.left - 10}
							y={yFor(tick)}
							text-anchor="end"
							dominant-baseline="middle"
							font-size="9.5"
							fill="var(--ink-subtle)"
							class="tabular-nums">{tick}</text
						>
					{/each}

					<!-- X labels: every 5th day + today -->
					{#each points as point, index (point.key)}
						{#if index % 5 === 0 || index === points.length - 1}
							<text
								x={point.x}
								y={chartHeight - 8}
								text-anchor={index === 0 ? 'start' : index === points.length - 1 ? 'end' : 'middle'}
								font-size="9.5"
								fill="var(--ink-subtle)">{shortLabel(point.key)}</text
							>
						{/if}
					{/each}

					<path d={areaPath} fill="var(--chart-1)" fill-opacity="0.1" />
					<path
						d={linePath}
						fill="none"
						stroke="var(--chart-1)"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
					/>

					{#if activePoint}
						<line
							x1={activePoint.x}
							x2={activePoint.x}
							y1={chartPadding.top}
							y2={baselineY}
							stroke="var(--ink-subtle)"
							stroke-width="1"
						/>
						<circle
							cx={activePoint.x}
							cy={activePoint.y}
							r="5"
							fill="var(--chart-1)"
							stroke="var(--surface)"
							stroke-width="2"
						/>
					{/if}
				</svg>

				{#if activePoint}
					<div
						class="pointer-events-none absolute top-1 z-10 rounded-lg bg-surface px-3 py-2 whitespace-nowrap shadow-pop ring-1 ring-line"
						style:left={`calc(${(activePoint.x / chartWidth) * 100}% + 0.75rem)`}
						style:transform={activePoint.x > chartWidth * 0.7
							? 'translateX(calc(-100% - 1.5rem))'
							: 'none'}
					>
						<p class="flex items-center gap-2 text-sm font-bold text-ink tabular-nums">
							<span class="h-0.5 w-3 rounded-full bg-[var(--chart-1)]"></span>
							{activePoint.count}
							{activePoint.count === 1 ? 'tegevus' : 'tegevust'}
						</p>
						<p class="mt-0.5 text-xs text-ink-muted">{longLabel(activePoint.key)}</p>
					</div>
				{/if}

				{#if totalLast30Days === 0}
					<div class="pointer-events-none absolute inset-0 grid place-items-center">
						<p
							class="rounded-full bg-surface/90 px-4 py-2 text-sm font-medium text-ink-muted ring-1 ring-line"
						>
							Viimase 30 päeva jooksul tegevusi ei logitud
						</p>
					</div>
				{/if}
			</div>
		</section>

		<!-- Recent activities -->
		<section class="ui-card">
			<div class="ui-card-title flex items-center justify-between gap-3">
				<h2>Viimased tegevused</h2>
				<Button
					variant="ghost"
					size="sm"
					href={resolve('/admin/[CompanyId]/activity', { CompanyId: companyId })}
				>
					Ava kõik tegevused
					<Icon name="arrow-right" size={15} />
				</Button>
			</div>

			{#if recentActivities.length === 0}
				<div class="flex flex-col items-center px-6 py-12 text-center">
					<span class="grid size-11 place-items-center rounded-full bg-forest-50 text-forest-600">
						<Icon name="activity" size={20} />
					</span>
					<p class="mt-3 text-sm text-ink-muted">Tegevused puuduvad.</p>
				</div>
			{:else}
				<div class="overflow-x-auto">
					<table class="w-full text-left text-sm">
						<thead>
							<tr class="ui-thead-row">
								<th class="ui-th">Kuupäev</th>
								<th class="ui-th">Tüüp</th>
								<th class="ui-th">Kirjeldus</th>
								<th class="ui-th">Kasutaja</th>
								<th class="ui-th w-16"><span class="sr-only">Ava</span></th>
							</tr>
						</thead>
						<tbody class="divide-y divide-line">
							{#each recentActivities as activity, i (activity.id)}
								<tr
									class="transition-colors hover:bg-forest-100/60 {i % 2 === 1
										? 'bg-surface-stripe'
										: ''}"
								>
									<td class="ui-td whitespace-nowrap text-ink tabular-nums"
										>{formatDateTime(activity.date)}</td
									>
									<td class="ui-td font-semibold whitespace-nowrap text-ink"
										>{activity.activityTypeName ?? '—'}</td
									>
									<td
										class="ui-td max-w-md truncate text-ink-muted"
										title={activity.description || undefined}>{activity.description || '—'}</td
									>
									<td class="ui-td whitespace-nowrap text-ink">{formatUserName(activity) || '—'}</td
									>
									<td class="ui-td py-2 text-right">
										<Button
											variant="ghost"
											size="sm"
											iconOnly
											href={resolve('/admin/[CompanyId]/activity/[ActivityId]', {
												CompanyId: companyId,
												ActivityId: activity.id
											})}
											aria-label="Vaata tegevust"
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
	{/if}
</div>

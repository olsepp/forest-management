<script lang="ts" module>
	import type {
		LandPropertyListDto,
		PropertyCadasterLinkDto
	} from '$lib/dtos/land-property/land-property-list.dto';

	/** Cadaster links for a property, falling back to bare numbers when ids are missing. */
	export function tableCadasters(property: LandPropertyListDto): PropertyCadasterLinkDto[] {
		const fromDto = Array.isArray(property.cadasters)
			? property.cadasters.filter((item) => Boolean(item?.cadastralNumber))
			: [];
		if (fromDto.length > 0) return fromDto;
		const fromNumbers = Array.isArray(property.cadastralNumbers) ? property.cadastralNumbers : [];
		return fromNumbers.filter(Boolean).map((cadastralNumber) => ({ id: '', cadastralNumber }));
	}
</script>

<script lang="ts">
	import { resolve } from '$app/paths';
	import FscBadge from '$lib/components/shared/FscBadge.svelte';
	import Badge from '$lib/components/ui/Badge.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';

	let { properties, companyId }: { properties: LandPropertyListDto[]; companyId: string } =
		$props();

	let expandedPropertyIds = $state<string[]>([]);

	function normalizeStatus(
		status: LandPropertyListDto['status'] | number | string | null | undefined
	): string {
		if (typeof status === 'string') {
			return status.toLowerCase();
		}
		if (typeof status === 'number') {
			if (status === 0) return 'active';
			if (status === 1) return 'inactive';
			if (status === 2) return 'sold';
		}
		return 'inactive';
	}

	function statusLabel(
		status: LandPropertyListDto['status'] | number | string | null | undefined
	): string {
		const normalized = normalizeStatus(status);
		if (normalized === 'active') return 'Aktiivne';
		if (normalized === 'sold') return 'Müüdud';
		return 'Mitteaktiivne';
	}

	function statusTone(
		status: LandPropertyListDto['status'] | number | string | null | undefined
	): 'forest' | 'amber' | 'neutral' {
		const normalized = normalizeStatus(status);
		if (normalized === 'active') return 'forest';
		if (normalized === 'sold') return 'amber';
		return 'neutral';
	}

	function isExpanded(propertyId: string): boolean {
		return expandedPropertyIds.includes(propertyId);
	}

	function formatDate(value: string | null): string {
		if (!value) return '—';
		const date = new Date(value);
		if (Number.isNaN(date.getTime())) return '—';
		return date.toLocaleDateString();
	}

	function toggleExpand(propertyId: string) {
		if (isExpanded(propertyId)) {
			expandedPropertyIds = expandedPropertyIds.filter((id) => id !== propertyId);
			return;
		}
		expandedPropertyIds = [...expandedPropertyIds, propertyId];
	}
</script>

<div class="overflow-x-auto">
	<table class="w-full min-w-[60rem] table-fixed text-left text-sm">
		<thead>
			<tr class="ui-thead-row">
				<th class="ui-th">Kinnistu</th>
				<th class="ui-th w-36">Registrinumber</th>
				<th class="ui-th w-44">Maakond</th>
				<th class="ui-th w-36">Olek</th>
				<th class="ui-th w-32">FSC</th>
				<th class="ui-th w-44">Katastrinumbrid</th>
				<th class="ui-th w-16"><span class="sr-only">Toimingud</span></th>
			</tr>
		</thead>
		<tbody class="divide-y divide-line">
			{#each properties as property, i (property.id)}
				{@const expanded = isExpanded(property.id)}
				{@const cadasters = tableCadasters(property)}
				<tr
					class="transition-colors hover:bg-forest-100/60 {expanded
						? 'bg-forest-100/60'
						: i % 2 === 1
							? 'bg-surface-stripe'
							: ''}"
				>
					<td class="ui-td">
						<a
							class="font-semibold text-ink hover:text-forest-700 hover:underline"
							href={resolve('/admin/[CompanyId]/landproperty/[LandPropertyId]', {
								CompanyId: companyId,
								LandPropertyId: property.id
							})}>{property.name}</a
						>
						{#if property.parish || property.village}
							<p class="mt-0.5 text-[0.8125rem] text-ink-muted">
								{[property.parish, property.village].filter(Boolean).join(' · ')}
							</p>
						{/if}
					</td>
					<td class="ui-td text-ink tabular-nums">{property.registrationNumber}</td>
					<td class="ui-td text-ink">{property.county}</td>
					<td class="ui-td">
						<Badge tone={statusTone(property.status)} dot>{statusLabel(property.status)}</Badge>
					</td>
					<td class="ui-td"><FscBadge isFsc={property.isFsc} /></td>
					<td class="ui-td">
						{#if cadasters.length === 0}
							<span class="text-ink-subtle">—</span>
						{:else}
							<div class="flex flex-col items-start gap-1">
								{#each cadasters as cadaster (`${property.id}:${cadaster.id || cadaster.cadastralNumber}`)}
									{#if cadaster.id}
										<a
											class="font-medium text-forest-700 tabular-nums hover:text-forest-900 hover:underline"
											href={resolve('/admin/[CompanyId]/cadaster/[CadasterId]', {
												CompanyId: companyId,
												CadasterId: cadaster.id
											})}>{cadaster.cadastralNumber}</a
										>
									{:else}
										<span class="text-ink-muted tabular-nums">{cadaster.cadastralNumber}</span>
									{/if}
								{/each}
							</div>
						{/if}
					</td>
					<td class="ui-td text-right">
						<Button
							variant="ghost"
							size="sm"
							iconOnly
							onclick={() => toggleExpand(property.id)}
							aria-label={expanded ? 'Peida detailid' : 'Näita detaile'}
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
											<dt class="ui-dt">Vald</dt>
											<dd class="ui-dd">{property.parish || '—'}</dd>
										</div>
										<div>
											<dt class="ui-dt">Küla</dt>
											<dd class="ui-dd">{property.village || '—'}</dd>
										</div>
										<div>
											<dt class="ui-dt">Ostukuupäev</dt>
											<dd class="ui-dd tabular-nums">{formatDate(property.boughtDate ?? null)}</dd>
										</div>
										<div>
											<dt class="ui-dt">Müügikuupäev</dt>
											<dd class="ui-dd tabular-nums">{formatDate(property.soldDate ?? null)}</dd>
										</div>
										<div>
											<dt class="ui-dt">Ettevõte</dt>
											<dd class="ui-dd">{property.companyName || '—'}</dd>
										</div>
										<div>
											<dt class="ui-dt">FSC</dt>
											<dd class="ui-dd">
												{#if property.isFsc}<FscBadge isFsc />{:else}Ei{/if}
											</dd>
										</div>
										<div class="col-span-full">
											<dt class="ui-dt">Katastrid</dt>
											<dd class="mt-1.5 flex flex-wrap gap-1.5">
												{#if cadasters.length === 0}
													<span class="text-sm text-ink-muted">Katastrid puuduvad.</span>
												{:else}
													{#each cadasters as cadaster (`${property.id}:${cadaster.id || cadaster.cadastralNumber}`)}
														{#if cadaster.id}
															<a
																class="rounded-md bg-forest-50 px-2 py-1 text-xs font-semibold text-forest-800 tabular-nums ring-1 ring-forest-200 transition-colors ring-inset hover:bg-forest-100"
																href={resolve('/admin/[CompanyId]/cadaster/[CadasterId]', {
																	CompanyId: companyId,
																	CadasterId: cadaster.id
																})}>{cadaster.cadastralNumber}</a
															>
														{:else}
															<span
																class="rounded-md bg-surface-muted px-2 py-1 text-xs font-semibold text-ink-muted tabular-nums ring-1 ring-line-strong ring-inset"
																>{cadaster.cadastralNumber}</span
															>
														{/if}
													{/each}
												{/if}
											</dd>
										</div>
									</dl>
									<Button
										variant="primary"
										size="sm"
										href={resolve('/admin/[CompanyId]/landproperty/[LandPropertyId]', {
											CompanyId: companyId,
											LandPropertyId: property.id
										})}
									>
										Ava kinnistu
										<Icon name="arrow-right" size={15} />
									</Button>
								</div>
								<p
									class="mt-4 border-t border-line pt-3 font-mono text-[0.6875rem] text-ink-subtle"
								>
									ID: {property.id}
								</p>
							</div>
						</td>
					</tr>
				{/if}
			{/each}
		</tbody>
	</table>
</div>

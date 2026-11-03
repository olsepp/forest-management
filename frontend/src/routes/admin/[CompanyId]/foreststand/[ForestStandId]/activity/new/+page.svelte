<script lang="ts">
	import { page } from '$app/stores';
	import { resolve } from '$app/paths';
	import ActivityForm from '$lib/components/admin/ActivityForm.svelte';
	import ActivityNewHeader from '$lib/components/admin/ActivityNewHeader.svelte';
	import type { ForestStandSummaryDto } from '$lib/dtos/forest-stand/forest-stand.dto';

	let { data }: { data: { forestStand: ForestStandSummaryDto } } = $props();
	let forestStand = $derived(data.forestStand);
	let isLoading = $derived(!forestStand);

	const companyId = $derived($page.params.CompanyId ?? '');
</script>

<div class="space-y-6">
	{#if isLoading}
		<div class="flex items-center gap-3 py-16 text-sm text-ink-muted">
			<span class="size-4 animate-spin rounded-full border-2 border-forest-200 border-t-forest-600"
			></span>
			Laadakse eraldist...
		</div>
	{:else if forestStand}
		<ActivityNewHeader
			{companyId}
			landProperty={{
				id: forestStand.landPropertyId!,
				name: forestStand.landPropertyName ?? '',
				isFsc: forestStand.landPropertyIsFsc
			}}
			cadaster={{
				id: forestStand.cadasterId,
				cadastralNumber: forestStand.cadasterCadastralNumber
			}}
			forestStand={{ id: forestStand.id, number: forestStand.number }}
		/>

		<ActivityForm
			{companyId}
			cadasterId={forestStand.cadasterId}
			forestStandId={forestStand.id}
			lockCadaster={true}
			redirectHref={`/admin/${companyId}/activity`}
			cancelHref={resolve('/admin/[CompanyId]/foreststand/[ForestStandId]', {
				CompanyId: companyId,
				ForestStandId: forestStand.id
			})}
			submitLabel="Logi tegevus"
		/>
	{/if}
</div>

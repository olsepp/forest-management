<script lang="ts">
	import { page } from '$app/stores';
	import { resolve } from '$app/paths';
	import ActivityForm from '$lib/components/admin/ActivityForm.svelte';
	import ActivityNewHeader from '$lib/components/admin/ActivityNewHeader.svelte';
	import type { CadasterSummaryDto } from '$lib/dtos/forest-stand/forest-stand.dto';

	let { data }: { data: { cadaster: CadasterSummaryDto } } = $props();
	let cadaster = $derived(data.cadaster);
	let isLoading = $derived(!cadaster);

	const companyId = $derived($page.params.CompanyId ?? '');
</script>

<div class="space-y-6">
	{#if isLoading}
		<div class="flex items-center gap-3 py-16 text-sm text-ink-muted">
			<span class="size-4 animate-spin rounded-full border-2 border-forest-200 border-t-forest-600"
			></span>
			Laetakse katastrit...
		</div>
	{:else if cadaster}
		<ActivityNewHeader
			{companyId}
			landProperty={{
				id: cadaster.landPropertyId,
				name: cadaster.landPropertyName,
				isFsc: cadaster.landPropertyIsFsc
			}}
			cadaster={{ id: cadaster.id, cadastralNumber: cadaster.cadastralNumber }}
		/>

		<ActivityForm
			{companyId}
			cadasterId={cadaster.id}
			lockCadaster={true}
			redirectHref={`/admin/${companyId}/activity`}
			cancelHref={resolve('/admin/[CompanyId]/cadaster/[CadasterId]', {
				CompanyId: companyId,
				CadasterId: cadaster.id
			})}
			submitLabel="Logi tegevus"
		/>
	{/if}
</div>

<script lang="ts">
	import Badge from '$lib/components/ui/Badge.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';

	let { isFsc = false }: { isFsc?: boolean } = $props();
</script>

{#if isFsc}
	<Badge tone="forest" class="fsc-badge">
		<Icon name="leaf" size={12} strokeWidth={2.25} />
		FSC 100%
	</Badge>
{/if}

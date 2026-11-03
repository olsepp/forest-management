<script lang="ts">
	import Icon from './Icon.svelte';

	let {
		currentPage,
		totalPages,
		onPageChange
	}: { currentPage: number; totalPages: number; onPageChange: (page: number) => void } = $props();

	// First, last and a window around the current page; null marks a gap.
	const pages = $derived.by(() => {
		const result: (number | null)[] = [];
		for (let p = 1; p <= totalPages; p++) {
			if (p === 1 || p === totalPages || Math.abs(p - currentPage) <= 1) {
				result.push(p);
			} else if (result[result.length - 1] !== null) {
				result.push(null);
			}
		}
		return result;
	});

	const base =
		'inline-flex h-8 min-w-8 items-center justify-center rounded-lg px-2 text-[0.8125rem] font-semibold tabular-nums transition-colors focus-visible:outline-none focus-visible:ring-3 focus-visible:ring-forest-500/30';
</script>

<nav class="flex items-center gap-1" aria-label="Lehekülgede navigeerimine">
	<button
		type="button"
		class="{base} text-ink-muted hover:bg-forest-50 hover:text-forest-800 disabled:pointer-events-none disabled:opacity-40"
		disabled={currentPage <= 1}
		onclick={() => onPageChange(currentPage - 1)}
		aria-label="Eelmine lehekülg"
	>
		<Icon name="chevron-left" size={16} />
	</button>

	{#each pages as p, i (p ?? `gap-${i}`)}
		{#if p === null}
			<span class="px-1 text-ink-subtle">…</span>
		{:else}
			<button
				type="button"
				class="{base} {p === currentPage
					? 'bg-forest-700 text-white'
					: 'text-ink-muted hover:bg-forest-50 hover:text-forest-800'}"
				aria-current={p === currentPage ? 'page' : undefined}
				onclick={() => onPageChange(p)}
			>
				{p}
			</button>
		{/if}
	{/each}

	<button
		type="button"
		class="{base} text-ink-muted hover:bg-forest-50 hover:text-forest-800 disabled:pointer-events-none disabled:opacity-40"
		disabled={currentPage >= totalPages}
		onclick={() => onPageChange(currentPage + 1)}
		aria-label="Järgmine lehekülg"
	>
		<Icon name="chevron-right" size={16} />
	</button>
</nav>

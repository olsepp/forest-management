<script lang="ts">
	import type { Snippet } from 'svelte';

	type Tone = 'neutral' | 'forest' | 'amber' | 'danger' | 'solid';

	let {
		tone = 'neutral',
		dot = false,
		class: className = '',
		children
	}: { tone?: Tone; dot?: boolean; class?: string; children: Snippet } = $props();

	const tones: Record<Tone, string> = {
		neutral: 'bg-line/70 text-ink-muted ring-line-strong',
		forest: 'bg-forest-50 text-forest-800 ring-forest-200',
		amber: 'bg-amber-50 text-amber-700 ring-amber-700/20',
		danger: 'bg-danger-50 text-danger-600 ring-danger-600/20',
		solid: 'bg-forest-700 text-white ring-forest-700'
	};

	const dots: Record<Tone, string> = {
		neutral: 'bg-ink-subtle',
		forest: 'bg-forest-500',
		amber: 'bg-amber-700',
		danger: 'bg-danger-600',
		solid: 'bg-white'
	};
</script>

<span
	class="inline-flex items-center gap-1.5 rounded-full px-2 py-0.5 text-xs font-semibold whitespace-nowrap ring-1 ring-inset {tones[
		tone
	]} {className}"
>
	{#if dot}<span class="size-1.5 rounded-full {dots[tone]}"></span>{/if}
	{@render children()}
</span>

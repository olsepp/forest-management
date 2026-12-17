<script lang="ts">
	import type { Snippet } from 'svelte';

	let {
		checked = $bindable(false),
		disabled = false,
		onchange,
		class: className = '',
		children
	}: {
		checked?: boolean;
		disabled?: boolean;
		onchange?: (checked: boolean) => void;
		class?: string;
		children?: Snippet;
	} = $props();

	function toggle() {
		checked = !checked;
		onchange?.(checked);
	}
</script>

<button
	type="button"
	role="switch"
	aria-checked={checked}
	{disabled}
	onclick={toggle}
	class="inline-flex h-10 items-center gap-2.5 rounded-control px-2 text-sm font-medium text-ink transition-colors hover:bg-forest-50 focus-visible:ring-3 focus-visible:ring-forest-500/30 focus-visible:outline-none disabled:cursor-default disabled:hover:bg-transparent {className}"
>
	<span
		class="relative inline-flex h-5 w-9 shrink-0 items-center rounded-full transition-colors {checked
			? 'bg-forest-600'
			: 'bg-line-strong'} {disabled ? 'opacity-60' : ''}"
	>
		<span
			class="size-4 rounded-full bg-white shadow transition-transform {checked
				? 'translate-x-[1.125rem]'
				: 'translate-x-0.5'}"
		></span>
	</span>
	{#if children}{@render children()}{/if}
</button>

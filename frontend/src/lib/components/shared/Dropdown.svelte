<script lang="ts">
	import type { Snippet } from 'svelte';

	type Option = {
		value: string;
		label: string;
	};

	type Props = {
		value?: string;
		options?: Option[];
		disabled?: boolean;
		placeholder?: string;
		required?: boolean;
		footer?: Snippet;
	};

	let {
		value = $bindable(''),
		options = [],
		disabled = false,
		placeholder = 'Vali',
		required = false,
		footer
	}: Props = $props();

	let isOpen = $state(false);
	let container: HTMLDivElement;

	let selectedLabel = $derived(options.find((o) => o.value === value)?.label ?? '');

	function toggle() {
		if (disabled) return;
		isOpen = !isOpen;
	}

	function select(val: string) {
		value = val;
		isOpen = false;
	}

	function handleWindowClick(event: MouseEvent) {
		if (isOpen && container && !container.contains(event.target as Node)) {
			isOpen = false;
		}
	}

	function handleKeydown(event: KeyboardEvent) {
		if (isOpen && event.key === 'Escape') {
			isOpen = false;
		}
	}
</script>

<svelte:window onclick={handleWindowClick} onkeydown={handleKeydown} />

<div class="dropdown" bind:this={container}>
	<button type="button" class="dropdown-trigger" onclick={toggle} aria-expanded={isOpen} {disabled}>
		<span class="dropdown-label">{selectedLabel || placeholder}</span>
		<svg
			class="dropdown-arrow"
			class:open={isOpen}
			viewBox="0 0 24 24"
			fill="none"
			stroke="currentColor"
			stroke-width="2.5"
			stroke-linecap="round"
			stroke-linejoin="round"
			aria-hidden="true"
		>
			<path d="M6 9l6 6 6-6" />
		</svg>
	</button>

	{#if isOpen}
		<div class="dropdown-menu">
			{#each options as opt (opt.value)}
				<button
					type="button"
					class="dropdown-option"
					class:selected={value === opt.value}
					onclick={() => select(opt.value)}
				>
					{opt.label}
				</button>
			{/each}

			{#if options.length === 0 && !footer}
				<div class="dropdown-empty">Pole valitav</div>
			{/if}

			{#if footer}
				<div class="dropdown-footer">
					{@render footer()}
				</div>
			{/if}
		</div>
	{/if}
</div>

<style>
	.dropdown {
		position: relative;
	}

	.dropdown-trigger {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.5rem;
		width: 100%;
		height: 2.5rem;
		padding: 0 0.75rem;
		min-width: 160px;
		border: 1px solid var(--line-strong);
		border-radius: var(--r-control);
		background: var(--surface);
		color: var(--ink);
		font-size: 0.875rem;
		font-family: inherit;
		box-shadow: 0 1px 2px rgba(16, 32, 24, 0.05);
		cursor: pointer;
		transition:
			border-color 0.15s ease,
			box-shadow 0.15s ease;
	}

	.dropdown-trigger:hover:not(:disabled) {
		border-color: var(--forest-300);
	}

	.dropdown-trigger:focus-visible,
	.dropdown-trigger[aria-expanded='true'] {
		outline: none;
		border-color: var(--forest-500);
		box-shadow: var(--ring-focus);
	}

	/* Disabled reads as a read-only field, matching .ui-input[readonly] */
	.dropdown-trigger:disabled {
		border-color: var(--line);
		background: var(--surface-muted);
		box-shadow: none;
		cursor: default;
	}

	.dropdown-trigger:disabled .dropdown-arrow {
		opacity: 0.35;
	}

	.dropdown-label {
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.dropdown-arrow {
		width: 1rem;
		height: 1rem;
		flex-shrink: 0;
		color: var(--ink-subtle);
		transition: transform 0.2s ease;
	}

	.dropdown-arrow.open {
		transform: rotate(180deg);
	}

	.dropdown-menu {
		position: absolute;
		top: calc(100% + 6px);
		left: 0;
		right: 0;
		z-index: 50;
		padding: 0.25rem;
		background: var(--surface) !important;
		border: 1px solid var(--line);
		border-radius: var(--r-control);
		box-shadow: var(--sh-pop);
		max-height: 260px;
		overflow-y: auto;
	}

	.dropdown-option {
		display: block;
		width: 100%;
		padding: 0.5rem 0.625rem;
		border: none !important;
		border-radius: 0.4rem;
		background: transparent !important;
		color: var(--ink);
		font-size: 0.875rem;
		font-family: inherit;
		text-align: left;
		cursor: pointer;
		transition: background 0.12s ease;
	}

	.dropdown-option:hover {
		background: var(--forest-50) !important;
		color: var(--forest-900) !important;
	}

	.dropdown-option.selected {
		background: var(--forest-100) !important;
		color: var(--forest-900) !important;
		font-weight: 600;
	}

	.dropdown-empty {
		padding: 0.5rem 0.625rem;
		color: var(--ink-muted);
		font-size: 0.85rem;
	}

	.dropdown-footer {
		border-top: 1px solid var(--line);
		margin-top: 0.25rem;
		padding: 0.5rem 0.625rem;
	}
</style>

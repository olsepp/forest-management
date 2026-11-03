<script lang="ts">
	import type { Snippet } from 'svelte';
	import Button from './Button.svelte';
	import Icon from './Icon.svelte';

	let {
		open,
		title,
		confirmLabel = 'Kustuta',
		busyLabel = 'Kustutamisel...',
		busy = false,
		onconfirm,
		oncancel,
		children
	}: {
		open: boolean;
		title: string;
		confirmLabel?: string;
		busyLabel?: string;
		busy?: boolean;
		onconfirm: () => void;
		oncancel: () => void;
		children: Snippet;
	} = $props();

	function handleKeydown(event: KeyboardEvent) {
		if (open && event.key === 'Escape' && !busy) oncancel();
	}
</script>

<svelte:window onkeydown={handleKeydown} />

{#if open}
	<div
		class="fixed inset-0 z-50 flex items-center justify-center bg-forest-950/40 p-4 backdrop-blur-[2px]"
	>
		<div
			class="w-full max-w-md rounded-card bg-surface p-6 shadow-pop"
			role="alertdialog"
			aria-modal="true"
			aria-labelledby="confirm-dialog-title"
		>
			<div class="flex gap-4">
				<span
					class="grid size-10 shrink-0 place-items-center rounded-full bg-danger-50 text-danger-600"
				>
					<Icon name="trash" size={18} />
				</span>
				<div>
					<h2 id="confirm-dialog-title" class="text-base font-bold text-ink">{title}</h2>
					<p class="mt-1 text-sm text-ink-muted">{@render children()}</p>
				</div>
			</div>
			<div class="mt-6 flex justify-end gap-2">
				<Button variant="ghost" onclick={oncancel} disabled={busy}>Tühista</Button>
				<Button variant="destructive" onclick={onconfirm} disabled={busy}>
					{busy ? busyLabel : confirmLabel}
				</Button>
			</div>
		</div>
	</div>
{/if}

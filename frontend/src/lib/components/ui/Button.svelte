<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { HTMLAnchorAttributes, HTMLButtonAttributes } from 'svelte/elements';

	type Variant = 'primary' | 'secondary' | 'ghost' | 'danger' | 'ghost-danger' | 'destructive';
	type Size = 'sm' | 'md';

	type Props = {
		variant?: Variant;
		size?: Size;
		/** Square button for a single icon; pass an aria-label. */
		iconOnly?: boolean;
		href?: string;
		class?: string;
		children: Snippet;
	} & Omit<HTMLButtonAttributes, 'class'> &
		Omit<HTMLAnchorAttributes, 'class'>;

	let {
		variant = 'secondary',
		size = 'md',
		iconOnly = false,
		href,
		type = 'button',
		class: className = '',
		children,
		...rest
	}: Props = $props();

	const variants: Record<Variant, string> = {
		primary:
			'bg-forest-700 text-white border-forest-700 shadow-sm hover:bg-forest-800 hover:border-forest-800',
		secondary:
			'bg-surface text-ink border-line-strong shadow-sm hover:bg-surface-muted hover:border-forest-300',
		ghost:
			'bg-transparent text-ink-muted border-transparent hover:bg-forest-50 hover:text-forest-800',
		danger:
			'bg-surface text-danger-600 border-line-strong hover:bg-danger-50 hover:border-danger-600/40',
		'ghost-danger':
			'bg-transparent text-ink-muted border-transparent hover:bg-danger-50 hover:text-danger-600',
		destructive:
			'bg-danger-600 text-white border-danger-600 shadow-sm hover:bg-danger-600/90 hover:border-danger-600/90'
	};

	const sizes: Record<Size, string> = { sm: 'h-8 px-3 text-[0.8125rem]', md: 'h-10 px-4 text-sm' };
	const iconSizes: Record<Size, string> = { sm: 'size-8', md: 'size-10' };

	const classes = $derived(
		[
			'inline-flex items-center justify-center gap-2 rounded-control border font-semibold whitespace-nowrap',
			'transition-colors duration-150 focus-visible:outline-none focus-visible:ring-3 focus-visible:ring-forest-500/30',
			'disabled:pointer-events-none disabled:opacity-50',
			variants[variant],
			iconOnly ? iconSizes[size] : sizes[size],
			className
		].join(' ')
	);
</script>

{#if href}
	<!-- eslint-disable-next-line svelte/no-navigation-without-resolve -- callers pass an already resolve()d href -->
	<a {href} class={classes} {...rest as HTMLAnchorAttributes}>{@render children()}</a>
{:else}
	<button {type} class={classes} {...rest as HTMLButtonAttributes}>{@render children()}</button>
{/if}

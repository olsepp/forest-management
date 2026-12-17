<script lang="ts">
	let { children } = $props();
</script>

<main class="min-w-0 flex-1">
	<div class="mx-auto w-full max-w-[1400px] px-8 py-8">
		{@render children()}
	</div>
</main>

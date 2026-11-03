<script lang="ts">
	import { invalidateAll } from '$app/navigation';
	import { authService } from '$lib/services/auth';
	import type { ActivityTypeListDto } from '$lib/dtos/activity-type/activity-type.dto';
	import Button from '$lib/components/ui/Button.svelte';
	import ConfirmDialog from '$lib/components/ui/ConfirmDialog.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';

	const endpoint = `/api/activitytypes`;

	let { data }: { data: { activityTypes: ActivityTypeListDto[] } } = $props();

	let activityTypes = $derived(data.activityTypes);
	let isLoading = $derived(data.activityTypes.length === 0);
	let isSubmitting = $state(false);
	let errorMessage = $state('');
	let successMessage = $state('');

	function dismissError() {
		errorMessage = '';
	}

	function dismissSuccess() {
		successMessage = '';
	}

	let createName = $state('');
	let editingId = $state<string | null>(null);
	let editName = $state('');
	let deletingId = $state<string | null>(null);

	async function authorizedFetch(url: string, init: RequestInit = {}) {
		const token = await authService.ensureValidToken();
		const headers = new Headers(init.headers);
		headers.set('Authorization', `Bearer ${token}`);

		if (init.body && !headers.has('Content-Type')) {
			headers.set('Content-Type', 'application/json');
		}

		return fetch(url, { ...init, headers });
	}

	function startEdit(item: ActivityTypeListDto) {
		editingId = item.id;
		editName = item.activityTypeName;
		errorMessage = '';
		successMessage = '';
	}

	function cancelEdit() {
		editingId = null;
		editName = '';
	}

	function startDelete(id: string) {
		deletingId = id;
		errorMessage = '';
		successMessage = '';
	}

	function cancelDelete() {
		deletingId = null;
	}

	async function createActivityType() {
		const name = createName.trim();
		if (!name) {
			errorMessage = 'Nimi on kohustuslik.';
			return;
		}

		try {
			isSubmitting = true;
			errorMessage = '';
			successMessage = '';

			const response = await authorizedFetch(endpoint, {
				method: 'POST',
				body: JSON.stringify({ activityTypeName: name })
			});

			if (!response.ok) {
				errorMessage = 'Tegevuse tüübi loomine ebaõnnestus.';
				return;
			}

			createName = '';
			successMessage = 'Tegevuse tüüp loodi.';
			await invalidateAll();
		} catch {
			errorMessage = 'Tegevuse tüübi loomine ebaõnnestus.';
		} finally {
			isSubmitting = false;
		}
	}

	async function updateActivityType(id: string) {
		const name = editName.trim();
		if (!name) {
			errorMessage = 'Nimi on kohustuslik.';
			return;
		}

		try {
			isSubmitting = true;
			errorMessage = '';
			successMessage = '';

			const response = await authorizedFetch(`${endpoint}/${id}`, {
				method: 'PUT',
				body: JSON.stringify({ id, activityTypeName: name })
			});

			if (!response.ok) {
				errorMessage = 'Tegevuse tüübi uuendamine ebaõnnestus.';
				return;
			}

			cancelEdit();
			successMessage = 'Tegevuse tüüp uuendati.';
			await invalidateAll();
		} catch {
			errorMessage = 'Tegevuse tüübi uuendamine ebaõnnestus.';
		} finally {
			isSubmitting = false;
		}
	}

	async function deleteActivityType(id: string) {
		try {
			isSubmitting = true;
			errorMessage = '';
			successMessage = '';

			const response = await authorizedFetch(`${endpoint}/${id}`, {
				method: 'DELETE'
			});

			if (!response.ok) {
				errorMessage = 'Tegevuse tüübi kustutamine ebaõnnestus.';
				return;
			}

			if (editingId === id) cancelEdit();
			deletingId = null;
			successMessage = 'Tegevuse tüüp kustutati.';
			await invalidateAll();
		} catch {
			errorMessage = 'Tegevuse tüübi kustutamine ebaõnnestus.';
		} finally {
			isSubmitting = false;
		}
	}
</script>

<div class="space-y-6">
	<header>
		<h1 class="text-2xl font-bold tracking-tight text-ink">Tegevuse tüübid</h1>
		<p class="mt-1 text-sm text-ink-muted">
			Tüübid, mida töötajad saavad tegevuste logimisel ja töökäskudes valida.
		</p>
	</header>

	{#if errorMessage}
		<div
			class="flex items-center gap-2 rounded-control bg-danger-50 px-4 py-3 text-sm font-medium text-danger-600"
			role="alert"
		>
			<Icon name="alert" size={16} />
			<span class="flex-1">{errorMessage}</span>
			<button
				type="button"
				onclick={dismissError}
				class="rounded p-0.5 hover:bg-danger-600/10"
				aria-label="Sulge"
			>
				<Icon name="x" size={15} />
			</button>
		</div>
	{/if}

	{#if successMessage}
		<div
			class="flex items-center gap-2 rounded-control bg-forest-50 px-4 py-3 text-sm font-medium text-forest-800"
			role="status"
		>
			<Icon name="check" size={16} />
			<span class="flex-1">{successMessage}</span>
			<button
				type="button"
				onclick={dismissSuccess}
				class="rounded p-0.5 hover:bg-forest-700/10"
				aria-label="Sulge"
			>
				<Icon name="x" size={15} />
			</button>
		</div>
	{/if}

	<div class="grid items-start gap-6 lg:grid-cols-[minmax(0,1fr)_22rem]">
		<!-- List -->
		<section class="ui-card">
			<div class="ui-card-title flex items-center justify-between">
				<h2>Kõik tüübid</h2>
				<span class="ui-count">{activityTypes.length}</span>
			</div>

			{#if isLoading}
				<div class="flex items-center justify-center gap-3 py-14 text-sm text-ink-muted">
					<span
						class="size-4 animate-spin rounded-full border-2 border-forest-200 border-t-forest-600"
					></span>
					Laetakse tegevuse tüüpe...
				</div>
			{:else if activityTypes.length === 0}
				<div class="flex flex-col items-center px-6 py-14 text-center">
					<span class="grid size-11 place-items-center rounded-full bg-forest-50 text-forest-600">
						<Icon name="tag" size={20} />
					</span>
					<p class="mt-3 text-sm text-ink-muted">Tegevuse tüüpe ei leitud.</p>
				</div>
			{:else}
				<ul class="divide-y divide-line">
					{#each activityTypes as item (item.id)}
						<li
							class="flex min-h-14 items-center gap-3 px-5 py-2.5 transition-colors {editingId ===
							item.id
								? 'bg-forest-50'
								: 'hover:bg-surface-stripe'}"
						>
							<span
								class="grid size-8 shrink-0 place-items-center rounded-lg bg-forest-100 text-forest-700"
							>
								<Icon name="tag" size={15} />
							</span>

							{#if editingId === item.id}
								<!-- svelte-ignore a11y_autofocus -->
								<input
									type="text"
									bind:value={editName}
									autofocus
									aria-label="Tegevuse tüübi nimi"
									onkeydown={(e) => {
										if (e.key === 'Enter') updateActivityType(item.id);
										if (e.key === 'Escape') cancelEdit();
									}}
									class="ui-input h-9 flex-1"
								/>
								<Button
									variant="primary"
									size="sm"
									onclick={() => updateActivityType(item.id)}
									disabled={isSubmitting}
								>
									Salvesta
								</Button>
								<Button variant="ghost" size="sm" onclick={cancelEdit}>Tühista</Button>
							{:else}
								<span class="flex-1 font-semibold text-ink">{item.activityTypeName}</span>
								<div class="flex gap-1">
									<Button
										variant="ghost"
										size="sm"
										iconOnly
										onclick={() => startEdit(item)}
										aria-label={`Muuda tüüpi ${item.activityTypeName}`}
										title="Muuda"
									>
										<Icon name="pencil" size={15} />
									</Button>
									<Button
										variant="ghost-danger"
										size="sm"
										iconOnly
										onclick={() => startDelete(item.id)}
										disabled={isSubmitting}
										aria-label={`Kustuta tüüp ${item.activityTypeName}`}
										title="Kustuta"
									>
										<Icon name="trash" size={15} />
									</Button>
								</div>
							{/if}
						</li>
					{/each}
				</ul>
			{/if}
		</section>

		<div class="space-y-4">
			<!-- Create -->
			<section class="ui-card">
				<h2 class="ui-card-title">Lisa uus tüüp</h2>
				<form
					class="space-y-3 p-5"
					onsubmit={(e) => {
						e.preventDefault();
						createActivityType();
					}}
				>
					<label class="ui-field">
						<span class="ui-label">Nimi</span>
						<input
							type="text"
							bind:value={createName}
							placeholder="nt Istutamine"
							class="ui-input"
						/>
					</label>
					<Button variant="primary" type="submit" disabled={isSubmitting} class="w-full">
						{isSubmitting ? 'Loomisel...' : 'Lisa tüüp'}
					</Button>
				</form>
			</section>

			<!-- Delete warning -->
			<aside class="flex gap-3 rounded-card border border-amber-700/20 bg-amber-50 p-4">
				<Icon name="alert" size={18} class="mt-0.5 text-amber-700" />
				<div class="text-sm">
					<p class="font-bold text-amber-700">NB!</p>
					<p class="mt-1 text-ink">
						Kustutades tegevuse tüübi, kustuvad ka kõik tegevused, mis tegevuse tüübiga seotud.
					</p>
				</div>
			</aside>
		</div>
	</div>
</div>

<ConfirmDialog
	open={deletingId !== null}
	title="Kustuta tegevuse tüüp"
	busy={isSubmitting}
	onconfirm={() => deleteActivityType(deletingId!)}
	oncancel={cancelDelete}
>
	Kas olete kindel, et soovite kustutada tegevuse tüübi „{activityTypes.find(
		(t) => t.id === deletingId
	)?.activityTypeName}”?
	<strong class="font-semibold text-danger-600"
		>Kõik selle tüübiga tegevused kustutatakse samuti.</strong
	>
	Seda toimingut ei saa tagasi võtta.
</ConfirmDialog>

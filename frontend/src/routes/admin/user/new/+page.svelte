<script lang="ts">
	import { resolve } from '$app/paths';
	import { authService } from '$lib/services/auth';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon, { type IconName } from '$lib/components/ui/Icon.svelte';

	let username = $state('');
	let email = $state('');
	let firstName = $state('');
	let lastName = $state('');
	let role = $state('Employee');
	let password = $state('');
	let showPassword = $state(false);

	let isSubmitting = $state(false);
	let errorMessage = $state('');
	let successMessage = $state('');

	function validatePassword(pw: string): string | null {
		if (pw.length < 6) return 'Parool peab olema vähemalt 6 märki pikk.';
		if (!/[A-Z]/.test(pw)) return 'Parool peab sisaldama vähemalt 1 suurtähte.';
		if (!/[0-9]/.test(pw)) return 'Parool peab sisaldama vähemalt 1 numbrit.';
		if (!/[^A-Za-z0-9]/.test(pw)) return 'Parool peab sisaldama vähemalt 1 sümbolit.';
		return null;
	}

	function validateUsername(uname: string): string | null {
		if (!uname.trim()) return 'Kasutajanimi on kohustuslik.';
		if (uname.trim().length < 6) return 'Kasutajanimi peab olema vähemalt 6 märki pikk.';
		if (!/^[A-Za-z0-9]+$/.test(uname.trim()))
			return 'Kasutajanimi võib sisaldada ainult tähti ja numbreid. Ei tohi sisaldada täpitähti ega sümboleid.';
		return null;
	}

	// Live checklist mirroring validatePassword's rules
	let passwordRules = $derived([
		{ label: 'Vähemalt 6 märki', ok: password.length >= 6 },
		{ label: '1 suurtäht', ok: /[A-Z]/.test(password) },
		{ label: '1 number', ok: /[0-9]/.test(password) },
		{ label: '1 sümbol', ok: /[^A-Za-z0-9]/.test(password) }
	]);

	const roles: { value: string; label: string; hint: string; icon: IconName }[] = [
		{
			value: 'Employee',
			label: 'Töötaja',
			hint: 'Logib tegevusi ja täidab töökäske',
			icon: 'user'
		},
		{
			value: 'Admin',
			label: 'Admin',
			hint: 'Haldab ettevõtteid, kasutajaid ja andmeid',
			icon: 'shield'
		}
	];

	async function createUser(event: SubmitEvent) {
		event.preventDefault();
		errorMessage = '';
		successMessage = '';

		const usernameError = validateUsername(username);
		if (usernameError) {
			errorMessage = usernameError;
			return;
		}

		const passwordError = validatePassword(password);
		if (passwordError) {
			errorMessage = passwordError;
			return;
		}

		isSubmitting = true;

		try {
			const token = await authService.ensureValidToken();

			const response = await fetch(`/api/users`, {
				method: 'POST',
				headers: {
					'Content-Type': 'application/json',
					Authorization: `Bearer ${token}`
				},
				body: JSON.stringify({
					username,
					email,
					firstName,
					lastName,
					role,
					password
				})
			});

			if (response.status === 201) {
				successMessage = 'Kasutajakonto loodi edukalt.';
				username = '';
				email = '';
				firstName = '';
				lastName = '';
				role = 'Employee';
				password = '';
				return;
			}

			if (response.status === 401) {
				errorMessage = 'Ligipääs puudub. Logige uuesti sisse.';
				return;
			}

			if (response.status === 403) {
				errorMessage = 'Keelatud. Vajalik on admini roll.';
				return;
			}

			if (response.status === 400) {
				const data = (await response.json().catch(() => null)) as { message?: string } | null;
				errorMessage =
					data?.message ||
					'Valideerimine ebaõnnestus. Kasutajanimi või e-post võib juba olemas olla.';
				return;
			}

			errorMessage = 'Kasutajakonto loomine ebaõnnestus.';
		} catch {
			errorMessage = 'Võrguviga. Proovige uuesti.';
		} finally {
			isSubmitting = false;
		}
	}
</script>

<div class="max-w-3xl space-y-6">
	<div>
		<nav class="flex items-center gap-1.5 text-sm text-ink-muted" aria-label="Asukoht">
			<a class="font-medium transition-colors hover:text-forest-700" href={resolve('/admin/user')}
				>Kasutajad</a
			>
			<Icon name="chevron-right" size={14} class="text-ink-subtle" />
			<span class="text-ink">Uus kasutaja</span>
		</nav>
		<h1 class="mt-3 text-2xl font-bold tracking-tight text-ink">Loo kasutajakonto</h1>
		<p class="mt-1 text-sm text-ink-muted">
			Uus kasutaja saab sisse logida kohe pärast konto loomist.
		</p>
	</div>

	<form onsubmit={createUser} class="ui-card">
		<div class="space-y-6 p-6">
			<fieldset>
				<legend class="ui-section-label">Isikuandmed</legend>
				<div class="mt-3 grid gap-4 sm:grid-cols-2">
					<label class="ui-field">
						<span class="ui-label">Eesnimi</span>
						<input bind:value={firstName} required autocomplete="off" class="ui-input" />
					</label>
					<label class="ui-field">
						<span class="ui-label">Perekonnanimi</span>
						<input bind:value={lastName} required autocomplete="off" class="ui-input" />
					</label>
				</div>
			</fieldset>

			<fieldset>
				<legend class="ui-section-label">Konto</legend>
				<div class="mt-3 grid gap-4 sm:grid-cols-2">
					<label class="ui-field">
						<span class="ui-label">Kasutajanimi</span>
						<input bind:value={username} required autocomplete="off" class="ui-input" />
						<span class="text-xs text-ink-subtle">Vähemalt 6 märki, ainult tähed ja numbrid.</span>
					</label>
					<label class="ui-field">
						<span class="ui-label">E-post</span>
						<input bind:value={email} type="email" required autocomplete="off" class="ui-input" />
					</label>
					<div class="ui-field sm:col-span-2">
						<label class="ui-label" for="new-user-password">Parool</label>
						<div class="relative sm:max-w-[calc(50%-0.5rem)]">
							<input
								id="new-user-password"
								bind:value={password}
								type={showPassword ? 'text' : 'password'}
								minlength="6"
								required
								autocomplete="new-password"
								class="ui-input pr-10"
							/>
							<button
								type="button"
								onclick={() => (showPassword = !showPassword)}
								class="absolute top-0 right-0 flex h-full w-10 items-center justify-center text-ink-subtle hover:text-ink"
								aria-label={showPassword ? 'Peida parool' : 'Näita parooli'}
							>
								<Icon name={showPassword ? 'eye-off' : 'eye'} size={17} />
							</button>
						</div>
						<ul class="mt-1 flex flex-wrap gap-x-4 gap-y-1">
							{#each passwordRules as rule (rule.label)}
								<li
									class="flex items-center gap-1.5 text-xs font-medium transition-colors {rule.ok
										? 'text-forest-700'
										: 'text-ink-subtle'}"
								>
									<span
										class="grid size-3.5 place-items-center rounded-full {rule.ok
											? 'bg-forest-600 text-white'
											: 'ring-1 ring-line-strong'}"
									>
										{#if rule.ok}<Icon name="check" size={9} strokeWidth={3.5} />{/if}
									</span>
									{rule.label}
								</li>
							{/each}
						</ul>
					</div>
				</div>
			</fieldset>

			<fieldset>
				<legend class="ui-section-label">Roll</legend>
				<div class="mt-3 grid gap-3 sm:grid-cols-2">
					{#each roles as option (option.value)}
						{@const selected = role === option.value}
						<label
							class="flex cursor-pointer items-start gap-3 rounded-control border p-3.5 transition-colors {selected
								? 'border-forest-500 bg-forest-50 ring-1 ring-forest-500'
								: 'border-line-strong hover:border-forest-300'}"
						>
							<input type="radio" bind:group={role} value={option.value} class="sr-only" />
							<span
								class="grid size-9 shrink-0 place-items-center rounded-lg {selected
									? 'bg-forest-700 text-white'
									: 'bg-surface-muted text-ink-muted'}"
							>
								<Icon name={option.icon} size={17} />
							</span>
							<span>
								<span class="block text-sm font-bold text-ink">{option.label}</span>
								<span class="block text-xs text-ink-muted">{option.hint}</span>
							</span>
						</label>
					{/each}
				</div>
			</fieldset>

			{#if errorMessage}
				<p
					class="flex items-center gap-2 rounded-control bg-danger-50 px-3 py-2 text-sm font-medium text-danger-600"
					role="alert"
				>
					<Icon name="alert" size={15} />
					{errorMessage}
				</p>
			{/if}

			{#if successMessage}
				<p
					class="flex items-center gap-2 rounded-control bg-forest-50 px-3 py-2 text-sm font-medium text-forest-800"
					role="status"
				>
					<Icon name="check" size={15} />
					{successMessage}
				</p>
			{/if}
		</div>

		<div class="flex justify-end gap-2 border-t border-line bg-surface-muted px-6 py-3">
			<Button variant="ghost" href={resolve('/admin/user')}>Tagasi kasutajate juurde</Button>
			<Button variant="primary" type="submit" disabled={isSubmitting}>
				<Icon name="plus" size={16} />
				{isSubmitting ? 'Loomine...' : 'Loo konto'}
			</Button>
		</div>
	</form>
</div>

<script lang="ts">
	import { resolve } from '$app/paths';
	import type { UserListDto, UserDetailsDto } from '$lib/dtos/user/user.dto';
	import Badge from '$lib/components/ui/Badge.svelte';
	import Button from '$lib/components/ui/Button.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';

	let {
		data
	}: { data: { users: UserListDto[]; userDetailsById: Record<string, UserDetailsDto> } } = $props();

	let expandedUserIds = $state<string[]>([]);

	function getFirstName(user: UserListDto | UserDetailsDto): string {
		if (typeof user.firstName === 'string' && user.firstName.trim()) return user.firstName;
		return '-';
	}

	function getLastName(user: UserListDto | UserDetailsDto): string {
		if (typeof user.lastName === 'string' && user.lastName.trim()) return user.lastName;
		return '-';
	}

	function isExpanded(userId: string): boolean {
		return expandedUserIds.includes(userId);
	}

	function toggleExpand(userId: string) {
		expandedUserIds = isExpanded(userId)
			? expandedUserIds.filter((id) => id !== userId)
			: [...expandedUserIds, userId];
	}

	const fieldLabels: Record<string, string> = {
		id: 'ID',
		username: 'Kasutajanimi',
		firstName: 'Eesnimi',
		lastName: 'Perekonnanimi',
		email: 'Email',
		role: 'Roll',
		companyId: 'Ettevõte ID',
		phone: 'Telefon',
		createdAt: 'Loodud',
		updatedAt: 'Muudetud',
		lastLogin: 'Viimane sisselogimine',
		isActive: 'Aktiivne',
		employeeId: 'Töötaja ID'
	};

	function detailEntries(user: UserDetailsDto): [string, unknown][] {
		return Object.entries(user).sort(([a], [b]) => a.localeCompare(b));
	}

	const roleLabels: Record<string, string> = {
		employee: 'Töötaja',
		Employee: 'Töötaja',
		admin: 'Admin',
		Admin: 'Admin'
	};

	function getFieldLabel(key: string): string {
		return fieldLabels[key] ?? key;
	}

	function getFieldValue(key: string, value: unknown): string {
		if (key === 'role' && typeof value === 'string') return roleLabels[value] ?? value;
		return typeof value === 'string' ? value : JSON.stringify(value);
	}

	function isAdminRole(role: unknown): boolean {
		return typeof role === 'string' && role.toLowerCase() === 'admin';
	}

	function initials(user: UserListDto | UserDetailsDto): string {
		const first = typeof user.firstName === 'string' ? user.firstName.trim() : '';
		const last = typeof user.lastName === 'string' ? user.lastName.trim() : '';
		const letters = `${first.charAt(0)}${last.charAt(0)}`;
		return (letters || (user.username ?? user.email ?? '?').charAt(0)).toUpperCase();
	}

	type RoleFilter = '' | 'admin' | 'employee';

	let searchQuery = $state('');
	let roleFilter = $state<RoleFilter>('');

	const roleFilters: { value: RoleFilter; label: string }[] = [
		{ value: '', label: 'Kõik' },
		{ value: 'admin', label: 'Adminid' },
		{ value: 'employee', label: 'Töötajad' }
	];

	function matchesRole(user: UserListDto, role: RoleFilter): boolean {
		if (!role) return true;
		return role === 'admin' ? isAdminRole(user.role) : !isAdminRole(user.role);
	}

	let filteredUsers = $derived.by(() => {
		const query = searchQuery.trim().toLowerCase();
		return data.users.filter((user) => {
			if (!matchesRole(user, roleFilter)) return false;
			if (!query) return true;
			const details = data.userDetailsById[user.id] ?? user;
			return [details.firstName, details.lastName, user.email, user.username]
				.filter((v): v is string => typeof v === 'string')
				.some((v) => v.toLowerCase().includes(query));
		});
	});

	// Raw ids are long and noisy; show them in mono so they read as identifiers
	const monoFields = new Set(['id', 'companyId', 'employeeId']);
</script>

<div class="space-y-6">
	<header class="flex flex-wrap items-end justify-between gap-4">
		<div>
			<h1 class="text-2xl font-bold tracking-tight text-ink">Kasutajad</h1>
			<p class="mt-1 text-sm text-ink-muted">
				Kokku <span class="font-semibold text-ink tabular-nums">{data.users.length}</span> kasutajat
			</p>
		</div>
		<Button variant="primary" href={resolve('/admin/user/new')}>
			<Icon name="plus" size={16} />
			Loo kasutaja
		</Button>
	</header>

	{#if data.users.length === 0}
		<div
			class="flex flex-col items-center rounded-card border border-dashed border-line-strong bg-surface px-6 py-16 text-center"
		>
			<span class="grid size-12 place-items-center rounded-full bg-forest-50 text-forest-600">
				<Icon name="users" size={24} />
			</span>
			<p class="mt-4 font-semibold text-ink">Kasutajaid ei leitud</p>
		</div>
	{:else}
		<section class="ui-card">
			<div class="flex flex-wrap items-center gap-3 border-b border-line p-4">
				<label class="relative min-w-64 flex-1">
					<span class="sr-only">Otsi kasutajaid</span>
					<Icon
						name="search"
						size={16}
						class="pointer-events-none absolute top-1/2 left-3 -translate-y-1/2 text-ink-subtle"
					/>
					<input
						type="search"
						bind:value={searchQuery}
						placeholder="Otsi nime, e-posti või kasutajanime järgi"
						class="ui-input pl-9"
					/>
				</label>
				<div
					class="inline-flex rounded-control bg-surface-muted p-1 ring-1 ring-line ring-inset"
					role="tablist"
					aria-label="Filtreeri rolli järgi"
				>
					{#each roleFilters as filter (filter.value)}
						{@const active = roleFilter === filter.value}
						<button
							type="button"
							role="tab"
							aria-selected={active}
							onclick={() => (roleFilter = filter.value)}
							class="inline-flex h-8 items-center gap-2 rounded-lg px-3 text-sm font-semibold transition-colors {active
								? 'bg-surface text-ink shadow-sm ring-1 ring-line'
								: 'text-ink-muted hover:text-ink'}"
						>
							{filter.label}
							<span
								class="rounded-full px-1.5 text-xs tabular-nums {active
									? 'bg-forest-100 text-forest-800'
									: 'bg-line text-ink-muted'}"
								>{data.users.filter((u) => matchesRole(u, filter.value)).length}</span
							>
						</button>
					{/each}
				</div>
			</div>

			{#if filteredUsers.length === 0}
				<div class="flex flex-col items-center px-6 py-14 text-center">
					<span
						class="grid size-11 place-items-center rounded-full bg-surface-muted text-ink-subtle"
					>
						<Icon name="search" size={20} />
					</span>
					<p class="mt-3 font-semibold text-ink">Tulemusi ei leitud</p>
				</div>
			{:else}
				<div class="overflow-x-auto">
					<table class="w-full text-left text-sm">
						<thead>
							<tr class="ui-thead-row">
								<th class="ui-th">Nimi</th>
								<th class="ui-th">E-post</th>
								<th class="ui-th">Roll</th>
								<th class="ui-th w-16"><span class="sr-only">Toimingud</span></th>
							</tr>
						</thead>
						<tbody class="divide-y divide-line">
							{#each filteredUsers as user, i (user.id)}
								{@const details = data.userDetailsById[user.id] ?? user}
								{@const expanded = isExpanded(user.id)}
								<tr
									class="transition-colors hover:bg-forest-100/60 {expanded
										? 'bg-forest-100/60'
										: i % 2 === 1
											? 'bg-surface-stripe'
											: ''}"
								>
									<td class="ui-td py-2.5">
										<div class="flex items-center gap-3">
											<span
												class="grid size-9 shrink-0 place-items-center rounded-full text-xs font-bold {isAdminRole(
													user.role
												)
													? 'bg-forest-700 text-white'
													: 'bg-forest-100 text-forest-800'}">{initials(details)}</span
											>
											<div class="min-w-0">
												<p class="truncate font-semibold text-ink">
													{getFirstName(details)}
													{getLastName(details)}
												</p>
												{#if user.username}
													<p class="truncate text-[0.8125rem] text-ink-muted">@{user.username}</p>
												{/if}
											</div>
										</div>
									</td>
									<td class="ui-td align-middle text-ink">{user.email}</td>
									<td class="ui-td align-middle">
										{#if isAdminRole(user.role)}
											<Badge tone="solid"
												><Icon name="shield" size={11} strokeWidth={2.5} />Admin</Badge
											>
										{:else}
											<Badge tone="neutral">Töötaja</Badge>
										{/if}
									</td>
									<td class="ui-td py-2 text-right align-middle">
										<Button
											variant="ghost"
											size="sm"
											iconOnly
											onclick={() => toggleExpand(user.id)}
											aria-label={expanded ? 'Peida kasutaja detailid' : 'Näita kasutaja detaile'}
											aria-expanded={expanded}
										>
											<Icon
												name="chevron-down"
												size={18}
												class="transition-transform duration-200 {expanded ? 'rotate-180' : ''}"
											/>
										</Button>
									</td>
								</tr>
								{#if expanded}
									<tr class="bg-forest-100/60">
										<td colspan="4" class="px-4 pt-1 pb-4">
											<div class="rounded-xl border border-line bg-surface p-5">
												<p class="ui-section-label">Kasutaja andmed</p>
												<dl
													class="mt-3 grid grid-cols-[repeat(auto-fill,minmax(14rem,1fr))] gap-x-6 gap-y-4"
												>
													{#each detailEntries(details) as [key, value] (key)}
														<div class="min-w-0">
															<dt class="ui-dt">{getFieldLabel(key)}</dt>
															<dd
																class="ui-dd break-all {monoFields.has(key)
																	? 'font-mono text-xs font-normal text-ink-muted'
																	: ''}"
															>
																{getFieldValue(key, value) || '—'}
															</dd>
														</div>
													{/each}
												</dl>
											</div>
										</td>
									</tr>
								{/if}
							{/each}
						</tbody>
					</table>
				</div>
				<div class="border-t border-line px-4 py-3">
					<p class="text-[0.8125rem] text-ink-muted tabular-nums">
						Näitan <span class="font-semibold text-ink">{filteredUsers.length}</span> / {data.users
							.length}
					</p>
				</div>
			{/if}
		</section>
	{/if}
</div>

<script lang="ts">
	import { resolve } from '$app/paths';
	import { goto } from '$app/navigation';
	import { page } from '$app/stores';
	import type { CompanyListDto } from '$lib/dtos/company/company.dto';
	import { onMount } from 'svelte';
	import { authService } from '$lib/services/auth';
	import logo from '$lib/assets/METSALO.png';
	import Icon, { type IconName } from '$lib/components/ui/Icon.svelte';

	type MenuItem = {
		label: string;
		href: string;
		icon: IconName;
	};

	const adminRootItems: MenuItem[] = [
		{ label: 'Ettevõtte valik', href: '/admin', icon: 'building' },
		{ label: 'Kasutajad', href: '/admin/user', icon: 'users' },
		{ label: 'Tegevuste tüübid', href: '/admin/activity-types', icon: 'tag' }
	];

	function getCompanyItems(companyId: string): MenuItem[] {
		return [
			{ label: 'Tegevused', href: `/admin/${companyId}/activity`, icon: 'activity' },
			{ label: 'Töökäsud', href: `/admin/${companyId}/workorder`, icon: 'clipboard' },
			{ label: 'Töölaud', href: `/admin/${companyId}/dashboard`, icon: 'dashboard' },
			{ label: 'Kinnistud', href: `/admin/${companyId}/landproperty`, icon: 'map' },
			{ label: 'Müüdud kinnistud', href: `/admin/${companyId}/landproperty-sold`, icon: 'archive' }
		];
	}

	const companyId = $derived.by(() => {
		const match = $page.url.pathname.match(/^\/admin\/([^/]+)(?:\/|$)/);
		if (!match) return null;

		const candidate = match[1];
		if (candidate === 'user' || candidate === 'activity-types') return null;

		return candidate;
	});

	let companies = $state<CompanyListDto[]>([]);

	onMount(async () => {
		try {
			const token = await authService.ensureValidToken();
			const response = await fetch(`/api/companies`, {
				headers: {
					Authorization: `Bearer ${token}`
				}
			});

			if (!response.ok) {
				companies = [];
				return;
			}

			companies = await response.json();
		} catch {
			companies = [];
		}
	});

	const companyName = $derived.by(() => {
		if (!companyId) return null;
		return companies.find((company) => company.id === companyId)?.name ?? companyId;
	});

	const menuItems = $derived(companyId ? getCompanyItems(companyId) : adminRootItems);

	function isActive(pathname: string, href: string): boolean {
		if (href === '/admin') {
			return pathname === '/admin';
		}

		return pathname === href || pathname.startsWith(`${href}/`);
	}

	async function handleSignOut() {
		await authService.logout();
		goto(resolve('/sign-in'));
	}

	const navItemBase =
		'flex items-center gap-3 rounded-lg px-3 py-2 text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-forest-300/50';
</script>

<aside class="sticky top-0 flex h-screen w-64 shrink-0 flex-col bg-forest-900 text-forest-100">
	<div class="flex items-center gap-3 px-5 pt-6 pb-5">
		<img src={logo} alt="" class="size-9 rounded-full ring-2 ring-white/10" />
		<div class="leading-tight">
			<p class="text-[0.95rem] font-bold tracking-tight text-white">Metsalo</p>
			<p class="text-xs text-forest-300">Adminpaneel</p>
		</div>
	</div>

	<div class="mx-3 mb-4 rounded-xl bg-white/5 px-3 py-3 ring-1 ring-white/10">
		<p class="text-[0.6875rem] font-semibold tracking-wider text-forest-300 uppercase">
			{companyId ? 'Ettevõte' : 'Vaade'}
		</p>
		<p class="mt-0.5 truncate text-sm font-semibold text-white" title={companyName ?? undefined}>
			{companyId ? companyName : 'Üldvaade'}
		</p>
		{#if companyId}
			<a
				href={resolve('/admin')}
				class="mt-2 inline-flex items-center gap-1.5 text-xs font-medium text-forest-300 transition-colors hover:text-white"
			>
				<Icon name="switch" size={13} />
				Vaheta ettevõtet
			</a>
		{/if}
	</div>

	<nav class="flex-1 space-y-0.5 overflow-auto px-3" aria-label="Adminpaneeli navigeerimine">
		<a
			href={resolve('/admin')}
			class="{navItemBase} {$page.url.pathname === '/admin'
				? 'bg-white/10 text-white'
				: 'text-forest-200 hover:bg-white/5 hover:text-white'}"
			aria-current={$page.url.pathname === '/admin' ? 'page' : undefined}
		>
			<Icon name="home" size={17} />
			Avaleht
		</a>

		<p
			class="px-3 pt-4 pb-1.5 text-[0.6875rem] font-semibold tracking-wider text-forest-400 uppercase"
		>
			{companyId ? 'Ettevõtte haldus' : 'Haldus'}
		</p>

		{#each menuItems as item (item.href)}
			{@const active = isActive($page.url.pathname, item.href)}
			<a
				href={resolve(item.href as unknown as '/')}
				class="{navItemBase} {active
					? 'bg-white/10 text-white'
					: 'text-forest-200 hover:bg-white/5 hover:text-white'}"
				aria-current={active ? 'page' : undefined}
			>
				<Icon name={item.icon} size={17} class={active ? 'text-forest-300' : ''} />
				{item.label}
			</a>
		{/each}
	</nav>

	<div class="border-t border-white/10 p-3">
		<button
			type="button"
			onclick={handleSignOut}
			class="{navItemBase} w-full text-forest-200 hover:bg-white/5 hover:text-white"
		>
			<Icon name="logout" size={17} />
			Logi välja
		</button>
	</div>
</aside>

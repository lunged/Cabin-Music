<script lang="ts">
	// Responsive art-tile grid with infinite-scroll pagination. Rendering is virtualized via CSS
	// `content-visibility: auto` (offscreen tiles aren't rendered) — cheap on weak hardware.
	import { onMount, type Snippet } from 'svelte';
	import ArtTile from './ArtTile.svelte';
	import type { Metadata, PageResult } from '$lib/plex/types';

	let {
		load,
		pageSize = 60,
		tileMin = 156,
		card
	}: {
		load: (start: number, size: number) => Promise<PageResult>;
		pageSize?: number;
		tileMin?: number;
		card?: Snippet<[Metadata, Metadata[]]>;
	} = $props();

	let items = $state<Metadata[]>([]);
	let nextOffset = $state(0);
	const seen = new Set<string>();
	let total = $state<number | null>(null);
	let loading = $state(false);
	let error = $state<string | null>(null);
	let sentinel: HTMLDivElement | undefined = $state();
	let io: IntersectionObserver | undefined;

	const done = $derived(total !== null && nextOffset >= total);

	async function loadMore() {
		if (loading || done) return;
		loading = true;
		error = null;
		try {
			const res = await load(nextOffset, pageSize);
			const end = res.nextOffset ?? (res.offset + res.items.length);
			const fresh = res.items.filter((item) => {
				const id = item.ratingKey ?? item.key ?? item.title;
				if (seen.has(id)) return false;
				seen.add(id);
				return true;
			});
			if (end <= nextOffset || (res.items.length && !fresh.length)) {
				total = nextOffset; // empty or repeated page from a server ignoring the offset
			} else {
				nextOffset = end;
				total = res.totalSize;
				items = [...items, ...fresh];
				// Re-arm: the observer only fires on change, so a sentinel still on screen after a
				// short page (big window / small Display size) would never trigger the next load.
				if (io && sentinel) {
					io.unobserve(sentinel);
					io.observe(sentinel);
				}
			}
		} catch (e) {
			error = e instanceof Error ? e.message : String(e);
		} finally {
			loading = false;
		}
	}

	onMount(() => {
		void loadMore();
		const obs = (io = new IntersectionObserver(
			(entries) => {
				if (entries.some((e) => e.isIntersecting)) void loadMore();
			},
			{ rootMargin: '800px' }
		));
		if (sentinel) obs.observe(sentinel);
		return () => obs.disconnect();
	});
</script>

<div class="grid" style="--tile-min: {tileMin / 16}rem">
	{#each items as item (item.ratingKey ?? item.key ?? item.title)}
		<div class="cell">
			{#if card}
				{@render card(item, items)}
			{:else}
				<ArtTile {item} size={tileMin} />
			{/if}
		</div>
	{/each}
</div>

{#if error}
	<p class="err">{error} <button class="retry" onclick={loadMore}>Retry</button></p>
{/if}

{#if !done}
	<div class="sentinel" bind:this={sentinel} aria-hidden="true">
		{#if loading}<div class="spinner"></div>{/if}
	</div>
{/if}

{#if done && !items.length}
	<p class="dim">Nothing here yet.</p>
{/if}

<style>
	.grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(var(--tile-min), 1fr));
		gap: 1.5rem 1rem;
		align-items: start;
	}
	.cell {
		content-visibility: auto;
		contain-intrinsic-size: auto var(--tile-min);
	}
	.sentinel {
		display: grid;
		place-items: center;
		min-height: 4rem;
	}
	.spinner {
		width: 2rem;
		height: 2rem;
		border-radius: 50%;
		border: 0.1875rem solid var(--surface);
		border-top-color: var(--accent);
		animation: spin 0.9s linear infinite;
	}
	.err {
		color: var(--accent);
		font-family: ui-monospace, Menlo, monospace;
		word-break: break-word;
	}
	.retry {
		margin-left: 0.75rem;
		padding: 0.3rem 0.9rem;
		border-radius: 999px;
		background: var(--surface);
		color: var(--text);
		font: inherit;
	}
	@keyframes spin {
		to {
			transform: rotate(360deg);
		}
	}
</style>

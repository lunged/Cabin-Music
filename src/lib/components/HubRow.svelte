<script lang="ts">
	import ArtTile from './ArtTile.svelte';
	import MixCard from './MixCard.svelte';
	import VirtualGrid from './VirtualGrid.svelte';
	import type { Metadata, PageResult } from '$lib/plex/types';

	let {
		title,
		items,
		tileSize = 168,
		variant = 'tile',
		subtitleFor,
		load,
		onItem
	}: {
		title: string;
		items: Metadata[];
		tileSize?: number;
		variant?: 'tile' | 'mix';
		subtitleFor?: (item: Metadata) => string;
		load?: (start: number, size: number) => Promise<PageResult>;
		onItem?: (item: Metadata, list: Metadata[]) => void;
	} = $props();
	let expanded = $state(false);
</script>

{#snippet card(item: Metadata, list: Metadata[])}
	{#if variant === 'mix'}
		<MixCard
			{item}
			size={tileSize}
			subtitle={subtitleFor ? subtitleFor(item) : undefined}
			onActivate={onItem ? () => onItem(item, list) : undefined}
		/>
	{:else}
		<ArtTile
			{item}
			size={tileSize}
			subtitle={subtitleFor ? subtitleFor(item) : undefined}
			onActivate={onItem ? () => onItem(item, list) : undefined}
		/>
	{/if}
{/snippet}

<section class="hub">
	<div class="heading">
		<h2>{title}</h2>
		{#if load}
			<button aria-expanded={expanded} aria-label={`${expanded ? 'Show less' : 'View all'} · ${title}`}
				onclick={() => (expanded = !expanded)}>{expanded ? 'Show less' : 'View all'}</button>
		{/if}
	</div>
	{#if expanded && load}
		<VirtualGrid {load} tileMin={tileSize} pageSize={variant === 'mix' ? 16 : 60} {card} />
	{:else}
		<div class="row">
			{#each items as item (item.ratingKey ?? item.key ?? item.title)}
				<div class="slot" style="width: {tileSize / 16}rem">
					{@render card(item, items)}
				</div>
			{/each}
		</div>
	{/if}
</section>

<style>
	.hub {
		margin-bottom: 2rem;
	}
	.heading {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		margin-bottom: 0.85rem;
	}
	.heading button {
		flex-shrink: 0;
		min-height: var(--tap-min);
		padding: 0 1.2rem;
		border-radius: 999px;
		background: var(--surface);
		color: var(--text);
		font-weight: 600;
	}
	h2 {
		margin: 0;
		font-size: clamp(1.05rem, 1.8vw, 1.3rem);
		font-weight: 600;
	}
	.row {
		display: flex;
		gap: 1rem;
		overflow-x: auto;
		overflow-y: hidden;
		padding-bottom: 0.5rem;
		scroll-snap-type: x proximity;
		-webkit-overflow-scrolling: touch;
		scrollbar-width: none;
	}
	.row::-webkit-scrollbar {
		display: none;
	}
	.slot {
		flex: 0 0 auto;
		scroll-snap-align: start;
	}
</style>

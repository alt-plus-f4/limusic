<script lang="ts">
	// The whole UI of the mini-player window (Rust `mini.rs`), shaped after Apple Music's mini
	// player. It is the same SPA as the main window (the root layout picks this when the window
	// label is `mini`), so it reads the same `playback` store and calls the same commands.
	//
	// Two layouts, chosen by the window's height (Rust sizes it and remembers the choice):
	//  - artwork (340x340): the cover is the window; title and transport float over it on hover.
	//  - lyrics (340x620): blurred cover behind everything, a small header, live lyrics, transport.
	// The window is undecorated and transparent, so this component paints the rounded card, and
	// `data-tauri-drag-region="deep"` makes all of it a drag handle except the controls.
	import { HugeiconsIcon } from '@hugeicons/svelte';
	import {
		PreviousIcon,
		NextIcon,
		PlayIcon,
		PauseIcon,
		RepeatIcon,
		RepeatOne01Icon,
		ThumbsUpIcon,
		MaximizeScreenIcon,
		Mic01Icon,
		VolumeHighIcon,
		VolumeMute02Icon,
		GoBackward15SecIcon,
		GoForward15SecIcon
	} from '@hugeicons/core-free-icons';
	import LogoMark from './LogoMark.svelte';
	import { fade } from 'svelte/transition';
	import { getCurrentWindow } from '@tauri-apps/api/window';
	import * as api from '$lib/api';
	import {
		playback,
		commitVolume,
		cycleRepeat,
		dragVolume,
		SKIP_SECS,
		skipBy,
		toggleMute,
		toggleNowPlayingRating,
		wheelVolume
	} from '$lib/player.svelte';
	import { thumb } from '$lib/thumb';
	import LyricsView from './LyricsView.svelte';
	import Marquee from './Marquee.svelte';
	import { t } from '$lib/i18n.svelte';
	import LiveBadge from './LiveBadge.svelte';
	import ShuffleMark from './ShuffleMark.svelte';

	const now = $derived(playback.now);
	const art = $derived(now?.thumbnail ? thumb(now.thumbnail, 720) : '');
	const shuffleOn = $derived(playback.queue.shuffle ?? false);
	const dynamicOn = $derived(shuffleOn && !!playback.queue.dynamic);
	const shuffleLabel = $derived(t(dynamicOn ? 'player.dynamic_shuffle' : 'player.shuffle'));
	const repeat = $derived(playback.queue.repeat ?? 'off');
	const episode = $derived(!!playback.now?.isEpisode);
	const likeable = $derived(!!now && !api.isLocalId(now.videoId));

	// Zoom never applies to this window, so CSS pixels are its logical size. The window is freely
	// resizable; like Apple's, it shows lyrics once it is clearly taller than wide.
	let height = $state(window.innerHeight);
	let width = $state(window.innerWidth);
	const lyrics = $derived(height > width * 1.25);
	// Bigger window, bigger type: the lyrics scale with the card instead of staying mini-sized.
	const lyricScale = $derived(Math.min(1.6, Math.max(0.85, width / 340)));

	// Undecorated, so the edges are ours to provide: invisible strips that hand the press to the
	// window manager's resize. Above the drag region, which would otherwise take the press.
	const appWindow = getCurrentWindow();
	type Edge = 'North' | 'South' | 'East' | 'West' | 'NorthEast' | 'NorthWest' | 'SouthEast' | 'SouthWest';
	function resize(e: MouseEvent, dir: Edge) {
		if (e.button !== 0) return;
		e.preventDefault();
		e.stopPropagation();
		appWindow.startResizeDragging(dir).catch(() => {});
	}
	const edges: { dir: Edge; cls: string }[] = [
		{ dir: 'North', cls: 'inset-x-4 top-0 h-1.5 cursor-ns-resize' },
		{ dir: 'South', cls: 'inset-x-4 bottom-0 h-1.5 cursor-ns-resize' },
		{ dir: 'West', cls: 'inset-y-4 left-0 w-1.5 cursor-ew-resize' },
		{ dir: 'East', cls: 'inset-y-4 right-0 w-1.5 cursor-ew-resize' },
		{ dir: 'NorthWest', cls: 'left-0 top-0 size-4 cursor-nwse-resize' },
		{ dir: 'NorthEast', cls: 'right-0 top-0 size-4 cursor-nesw-resize' },
		{ dir: 'SouthWest', cls: 'bottom-0 left-0 size-4 cursor-nesw-resize' },
		{ dir: 'SouthEast', cls: 'bottom-0 right-0 size-4 cursor-nwse-resize' }
	];
	// "Compact" in Rust is the artwork-only card; a failed resize leaves the layout as it was.
	const setLyrics = (on: boolean) => api.setMiniCompact(!on).catch(() => {});

	let justLiked = $state(false);
	function toggleLike() {
		if (playback.rating !== 'like') justLiked = true;
		toggleNowPlayingRating();
	}

	// Seek: hold the dragged value locally so position ticks can't yank the thumb from the pointer.
	let seekDrag = $state<number | null>(null);
	const shownPosition = $derived((seekDrag ?? playback.position) / playback.speed);
	const shownDuration = $derived(playback.duration / playback.speed);
	const pct = $derived(shownDuration ? Math.min(100, (shownPosition / shownDuration) * 100) : 0);
	function onSeekInput(e: Event) {
		seekDrag = Number((e.target as HTMLInputElement).value) * playback.speed;
	}
	function onSeekCommit(e: Event) {
		const v = Number((e.target as HTMLInputElement).value) * playback.speed;
		playback.position = v;
		seekDrag = null;
		api.seek(v);
	}
	const fmt = (s: number) => {
		if (!Number.isFinite(s) || s < 0) s = 0;
		const m = Math.floor(s / 60);
		return `${m}:${String(Math.floor(s % 60)).padStart(2, '0')}`;
	};

	const glassBtn =
		'flex size-8 shrink-0 cursor-pointer items-center justify-center rounded-full text-white/80 transition hover:bg-white/15 hover:text-white active:scale-90';
	const chip =
		'flex size-7 shrink-0 cursor-pointer items-center justify-center rounded-full bg-black/30 text-white/85 backdrop-blur-md transition hover:bg-black/50 hover:text-white';
</script>

<svelte:window bind:innerHeight={height} bind:innerWidth={width} />

{#snippet seekBar()}
	{#if now?.live}
		<div class="flex h-5 items-center justify-center"><LiveBadge onArt /></div>
	{:else}
		<div class="mini-seek relative h-4" style="--pct:{pct}%">
			<input
				type="range"
				min="0"
				max={shownDuration || 0}
				step="0.1"
				value={shownPosition}
				oninput={onSeekInput}
				onchange={onSeekCommit}
				aria-label={t('a11y.seek')}
			/>
		</div>
		<div class="-mt-0.5 flex justify-between text-[10px] font-medium tabular-nums text-white/55">
			<span>{fmt(shownPosition)}</span>
			<span>-{fmt(shownDuration - shownPosition)}</span>
		</div>
	{/if}
{/snippet}

{#snippet transport(big: boolean)}
	<div class="flex items-center justify-center {big ? 'gap-5' : 'gap-3'}">
		{#if episode}
			<button class={glassBtn} onclick={() => skipBy(-SKIP_SECS)} aria-label={t('player.skip_back', { seconds: SKIP_SECS })}>
				<HugeiconsIcon icon={GoBackward15SecIcon} class="h-4 w-4" />
			</button>
		{:else if big}
			<button
				class="{glassBtn} {shuffleOn ? '!text-white' : '!text-white/45'}"
				onclick={() => api.toggleShuffle()}
				aria-label={shuffleLabel}
				aria-pressed={shuffleOn}
			>
				<ShuffleMark dynamic={dynamicOn} class="h-4 w-4" />
			</button>
		{/if}
		<button class={glassBtn} onclick={() => api.prevTrack()} aria-label={t('a11y.previous')}>
			<HugeiconsIcon icon={PreviousIcon} class="h-5 w-5 fill-current" />
		</button>
		<button
			class="flex {big ? 'size-12' : 'size-11'} shrink-0 cursor-pointer items-center justify-center rounded-full bg-white text-black shadow-lg shadow-black/30 transition hover:scale-105 active:scale-95"
			onclick={() => api.togglePause()}
			aria-label={playback.paused ? t('player.play') : t('player.pause')}
		>
			<HugeiconsIcon icon={PauseIcon} altIcon={PlayIcon} showAlt={playback.paused} class="h-5 w-5 fill-current" />
		</button>
		<button class={glassBtn} onclick={() => api.nextTrack()} aria-label={t('a11y.next')}>
			<HugeiconsIcon icon={NextIcon} class="h-5 w-5 fill-current" />
		</button>
		{#if episode}
			<button class={glassBtn} onclick={() => skipBy(SKIP_SECS)} aria-label={t('player.skip_forward', { seconds: SKIP_SECS })}>
				<HugeiconsIcon icon={GoForward15SecIcon} class="h-4 w-4" />
			</button>
		{:else if big}
			<button
				class="{glassBtn} {repeat !== 'off' ? '!text-white' : '!text-white/45'}"
				onclick={cycleRepeat}
				aria-pressed={repeat !== 'off'}
				aria-label={t('player.repeat_state', {
					state: repeat === 'off' ? t('player.repeat_off') : repeat === 'one' ? t('player.repeat_one') : t('player.repeat_all')
				})}
			>
				<HugeiconsIcon icon={RepeatIcon} altIcon={RepeatOne01Icon} showAlt={repeat === 'one'} class="h-4 w-4" />
			</button>
		{/if}
	</div>
{/snippet}

{#snippet topChips()}
	<!-- The way out (back to the full app) and the lyrics switch. Shown on hover, like Apple's. -->
	<div
		class="absolute inset-x-0 top-0 z-20 flex items-center justify-between p-2.5 opacity-0 transition-opacity duration-200 group-hover:opacity-100 focus-within:opacity-100"
	>
		<button class={chip} onclick={() => api.closeMini().catch(() => {})} title={t('common.back')} aria-label={t('common.back')}>
			<HugeiconsIcon icon={MaximizeScreenIcon} class="h-3.5 w-3.5" />
		</button>
		<button
			class="{chip} {lyrics ? '!bg-white !text-black' : ''}"
			onclick={() => setLyrics(!lyrics)}
			title={t('player.lyrics')}
			aria-label={t('player.lyrics')}
			aria-pressed={lyrics}
		>
			<HugeiconsIcon icon={Mic01Icon} class="h-3.5 w-3.5" />
		</button>
	</div>
{/snippet}

<div
	data-tauri-drag-region="deep"
	class="group relative flex h-screen w-screen select-none flex-col overflow-hidden rounded-[22px] bg-neutral-950 text-white"
>
	{#each edges as edge (edge.dir)}
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div class="absolute z-50 {edge.cls}" onmousedown={(e) => resize(e, edge.dir)}></div>
	{/each}

	<!-- The blurred cover: the room every control sits in. Keyed so a track change cross-fades. -->
	{#key now?.videoId}
		{#if art}
			<img
				src={art}
				alt=""
				in:fade={{ duration: 500 }}
				class="pointer-events-none absolute inset-0 h-full w-full scale-150 object-cover opacity-90 blur-3xl saturate-[1.6]"
			/>
		{/if}
	{/key}
	<div class="pointer-events-none absolute inset-0 bg-gradient-to-b from-black/20 via-black/35 to-black/60"></div>

	{@render topChips()}

	{#if !lyrics}
		<!-- Artwork card: the cover fills the window. -->
		{#key now?.videoId}
			{#if art}
				<img src={art} alt="" in:fade={{ duration: 300 }} class="pointer-events-none absolute inset-0 h-full w-full object-cover" />
			{:else}
				<div class="absolute inset-0 flex items-center justify-center text-white/15"><LogoMark class="size-1/2" /></div>
			{/if}
		{/key}
		<!-- Title always readable at the bottom; the controls rise in on hover. -->
		<div
			class="pointer-events-none absolute inset-x-0 bottom-0 h-3/5 bg-gradient-to-t from-black/85 via-black/45 to-transparent transition-opacity duration-300"
		></div>
		<div class="relative mt-auto flex flex-col gap-2 px-4 pb-3.5">
			<div class="translate-y-[5.5rem] transition-transform duration-300 ease-out group-hover:translate-y-0 group-focus-within:translate-y-0">
				<div class="min-w-0 [text-shadow:0_1px_6px_rgb(0_0_0/0.6)]">
					<Marquee text={now?.title ?? t('player.not_playing')} class="font-heading text-base font-semibold leading-tight" />
					<Marquee text={now?.artists ?? ''} class="text-sm leading-snug text-white/70" />
				</div>
				<div class="mt-2 opacity-0 transition-opacity duration-300 group-hover:opacity-100 group-focus-within:opacity-100">
					{@render seekBar()}
					<div class="mt-1">{@render transport(false)}</div>
				</div>
			</div>
		</div>
	{:else}
		<!-- Lyrics card: header, lyrics, transport. -->
		<div class="relative flex items-center gap-3 px-4 pb-2 pt-12">
			{#if art}
				<img src={art} alt="" class="size-14 shrink-0 rounded-lg object-cover shadow-lg shadow-black/40" />
			{:else}
				<div class="flex size-14 shrink-0 items-center justify-center rounded-lg bg-white/10 text-white/20"><LogoMark class="size-3/4" /></div>
			{/if}
			<div class="min-w-0 flex-1">
				<Marquee text={now?.title ?? t('player.not_playing')} class="font-heading text-[0.95rem] font-semibold leading-tight" />
				<Marquee text={now?.artists ?? ''} class="text-xs leading-snug text-white/65" />
			</div>
			{#if likeable}
				<button
					class={glassBtn}
					onclick={toggleLike}
					aria-label={playback.rating === 'like' ? t('player.remove_from_liked') : t('player.save_to_liked')}
				>
					<span class="flex" class:animate-heart-pop={justLiked} onanimationend={() => (justLiked = false)}>
						<HugeiconsIcon icon={ThumbsUpIcon} class="h-4 w-4 {playback.rating === 'like' ? 'fill-current' : ''}" />
					</span>
				</button>
			{/if}
		</div>

		<!-- White lyrics on the blurred cover: re-scope the theme tokens LyricsView paints with. -->
		<div
			class="mini-lyrics relative flex min-h-0 flex-1 flex-col overflow-hidden px-3"
			style:zoom={lyricScale}
			style="mask-image:linear-gradient(to bottom,transparent 0,#000 14%,#000 82%,transparent 100%);-webkit-mask-image:linear-gradient(to bottom,transparent 0,#000 14%,#000 82%,transparent 100%)"
		>
			<LyricsView compact apple />
		</div>

		<div class="relative flex flex-col gap-2 px-5 pb-4 pt-1">
			{@render seekBar()}
			{@render transport(true)}
			<div class="flex items-center gap-2 text-white/60">
				<button class="cursor-pointer transition hover:text-white" onclick={toggleMute} aria-label={playback.volume === 0 ? t('player.unmute') : t('player.mute')}>
					<HugeiconsIcon icon={VolumeHighIcon} altIcon={VolumeMute02Icon} showAlt={playback.volume === 0} class="h-3.5 w-3.5" />
				</button>
				<div class="mini-seek relative h-4 flex-1" style="--pct:{playback.volume}%">
					<input
						type="range"
						min="0"
						max="100"
						value={playback.volume}
						oninput={(e) => dragVolume(Number(e.currentTarget.value))}
						onchange={(e) => commitVolume(Number(e.currentTarget.value))}
						onwheel={wheelVolume}
						aria-label={t('a11y.volume')}
					/>
				</div>
			</div>
		</div>
	{/if}
</div>

<style>
	.mini-lyrics {
		--foreground: #fff;
		--muted-foreground: rgb(255 255 255 / 0.55);
		--border: rgb(255 255 255 / 0.15);
	}
	/* Apple-style thin bar that thickens under the pointer. */
	.mini-seek input {
		position: absolute;
		inset: 0;
		width: 100%;
		margin: 0;
		appearance: none;
		-webkit-appearance: none;
		background: transparent;
		cursor: pointer;
	}
	.mini-seek input::-webkit-slider-runnable-track {
		height: 4px;
		border-radius: 999px;
		background: linear-gradient(to right, rgb(255 255 255 / 0.9) var(--pct), rgb(255 255 255 / 0.22) var(--pct));
		transition: height 0.15s;
	}
	.mini-seek:hover input::-webkit-slider-runnable-track {
		height: 7px;
	}
	.mini-seek input::-webkit-slider-thumb {
		-webkit-appearance: none;
		width: 0;
		height: 0;
	}
</style>

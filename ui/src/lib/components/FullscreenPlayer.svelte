<script lang="ts">
	// Apple Music style full screen player: the cover's own colours drift behind everything, the
	// artwork sits large on the left with the transport under it, and live lyrics fill the right.
	// Mounted by +layout behind `ui.fullscreenOpen`; mounting is what puts the window in fullscreen,
	// through the same Rust command theater mode uses (it also restores a maximized window after).
	import { onMount } from 'svelte';
	import { fade, scale } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import { beforeNavigate } from '$app/navigation';
	import { HugeiconsIcon } from '@hugeicons/svelte';
	import {
		ArrowDown01Icon,
		PreviousIcon,
		NextIcon,
		PlayIcon,
		PauseIcon,
		RepeatIcon,
		RepeatOne01Icon,
		Mic01Icon,
		ThumbsUpIcon,
		VolumeHighIcon,
		VolumeLowIcon,
		VolumeMute02Icon,
		PictureInPictureOnIcon
	} from '@hugeicons/core-free-icons';
	import * as api from '$lib/api';
	import {
		playback,
		commitVolume,
		cycleRepeat,
		dragVolume,
		toggleMute,
		toggleNowPlayingRating,
		toast,
		ui,
		wheelVolume
	} from '$lib/player.svelte';
	import { thumb } from '$lib/thumb';
	import { t } from '$lib/i18n.svelte';
	import LogoMark from './LogoMark.svelte';
	import LyricsView from './LyricsView.svelte';
	import Marquee from './Marquee.svelte';
	import LiveBadge from './LiveBadge.svelte';
	import ShuffleMark from './ShuffleMark.svelte';

	const close = () => (ui.fullscreenOpen = false);
	beforeNavigate(close);

	onMount(() => {
		api.theaterFullscreen(true).catch((e) => console.error('fullscreen player failed', e));
		return () => void api.theaterFullscreen(false).catch(() => {});
	});

	// Lyrics on by default, like Apple's. Remembered for the session only.
	let showLyrics = $state(true);

	const now = $derived(playback.now);
	const art = $derived(now?.thumbnail ? thumb(now.thumbnail, 1200) : '');
	const likeable = $derived(!!now && !api.isLocalId(now.videoId));
	const shuffleOn = $derived(playback.queue.shuffle ?? false);
	const dynamicOn = $derived(shuffleOn && !!playback.queue.dynamic);
	const repeat = $derived(playback.queue.repeat ?? 'off');

	let seekDrag = $state<number | null>(null);
	const shownPosition = $derived((seekDrag ?? playback.position) / playback.speed);
	const shownDuration = $derived(playback.duration / playback.speed);
	const pct = $derived(shownDuration ? Math.min(100, (shownPosition / shownDuration) * 100) : 0);
	const fmt = (s: number) => {
		if (!Number.isFinite(s) || s < 0) s = 0;
		const h = Math.floor(s / 3600);
		const m = Math.floor((s % 3600) / 60);
		const sec = String(Math.floor(s % 60)).padStart(2, '0');
		return h ? `${h}:${String(m).padStart(2, '0')}:${sec}` : `${m}:${sec}`;
	};

	// Calm: after a few still seconds the chrome and pointer fade, like every full screen player.
	let idle = $state(false);
	let timer: ReturnType<typeof setTimeout>;
	let lastX = NaN;
	let lastY = NaN;
	function wake() {
		idle = false;
		clearTimeout(timer);
		timer = setTimeout(() => (idle = !playback.paused), 3500);
	}
	function onMove(e: PointerEvent) {
		// WebKit fires a pointermove of its own when lyrics scroll under a still pointer.
		if (e.screenX === lastX && e.screenY === lastY) return;
		lastX = e.screenX;
		lastY = e.screenY;
		wake();
	}
	function onKey(e: KeyboardEvent) {
		wake();
		if (e.key === 'Escape') {
			e.preventDefault();
			close();
		}
	}
	onMount(() => {
		wake();
		return () => clearTimeout(timer);
	});

	async function toMini() {
		close();
		try {
			await api.openMini();
			await api.setMiniCompact(!showLyrics);
		} catch (e) {
			toast.error(String(e));
		}
	}

	const ctl =
		'flex size-10 shrink-0 cursor-pointer items-center justify-center rounded-full text-white/80 transition hover:bg-white/10 hover:text-white active:scale-90';
</script>

<svelte:window onkeydown={onKey} />

<!-- Above the app and titlebar; below dialogs, menus and toasts. -->
<section
	class="fixed inset-0 z-40 flex overflow-hidden bg-neutral-950 text-white {idle ? 'cursor-none' : ''}"
	transition:fade={{ duration: 260 }}
	onpointermove={onMove}
	aria-label={t('player.fullscreen_player')}
>
	<!-- The backdrop: two copies of the cover, hugely blurred, drifting against each other. -->
	{#key now?.videoId}
		<div class="fs-backdrop pointer-events-none absolute inset-0" in:fade={{ duration: 900 }}>
			{#if art}
				<img src={art} alt="" class="fs-blob fs-blob-a" />
				<img src={art} alt="" class="fs-blob fs-blob-b" />
			{/if}
		</div>
	{/key}
	<div class="pointer-events-none absolute inset-0 bg-black/40"></div>
	<div class="fs-grain pointer-events-none absolute inset-0 opacity-[0.07] mix-blend-overlay"></div>

	<!-- Top strip -->
	<div
		class="absolute inset-x-0 top-0 z-10 flex items-center justify-between p-5 transition-opacity duration-500 {idle
			? 'opacity-0'
			: 'opacity-100'}"
	>
		<button class={ctl} onclick={close} title="{t('common.close')} (Esc)" aria-label={t('common.close')}>
			<HugeiconsIcon icon={ArrowDown01Icon} class="h-6 w-6" />
		</button>
		<div class="flex items-center gap-1">
			<button class={ctl} onclick={toMini} title={t('player.mini_player')} aria-label={t('player.mini_player')}>
				<HugeiconsIcon icon={PictureInPictureOnIcon} class="h-5 w-5" />
			</button>
			<button
				class="{ctl} {showLyrics ? '!bg-white/90 !text-black' : ''}"
				onclick={() => (showLyrics = !showLyrics)}
				aria-pressed={showLyrics}
				title={t('player.lyrics')}
				aria-label={t('player.lyrics')}
			>
				<HugeiconsIcon icon={Mic01Icon} class="h-5 w-5" />
			</button>
		</div>
	</div>

	<div
		class="relative z-0 mx-auto grid w-full max-w-[1500px] items-center gap-[6vw] px-[7vw] transition-[grid-template-columns] duration-500 ease-out {showLyrics
			? 'grid-cols-[minmax(0,0.85fr)_minmax(0,1.15fr)]'
			: 'grid-cols-[minmax(0,1fr)]'}"
	>
		<!-- Left: cover, title, transport. -->
		<div class="mx-auto flex w-full max-w-[min(34rem,62vh)] flex-col">
			{#key now?.videoId}
				<div
					in:scale={{ start: 0.94, duration: 450, easing: cubicOut }}
					class="relative aspect-square w-full overflow-hidden rounded-2xl shadow-[0_40px_90px_-20px_rgb(0_0_0/0.75)] transition-transform duration-700 ease-[cubic-bezier(0.2,0.8,0.2,1)] {playback.paused
						? 'scale-[0.86]'
						: 'scale-100'}"
				>
					{#if art}
						<img src={art} alt="" class="h-full w-full object-cover" />
					{:else}
						<div class="flex h-full w-full items-center justify-center bg-white/5 text-white/15">
							<LogoMark class="size-1/2" />
						</div>
					{/if}
				</div>
			{/key}

			<div class="mt-8 flex items-start gap-3">
				<div class="min-w-0 flex-1">
					<Marquee text={now?.title ?? t('player.not_playing')} class="font-heading text-2xl font-bold leading-tight" />
					<Marquee text={now?.artists ?? ''} class="mt-0.5 text-lg leading-snug text-white/60" />
				</div>
				{#if likeable}
					<button
						class={ctl}
						onclick={() => toggleNowPlayingRating()}
						aria-label={playback.rating === 'like' ? t('player.remove_from_liked') : t('player.save_to_liked')}
					>
						<HugeiconsIcon icon={ThumbsUpIcon} class="h-5 w-5 {playback.rating === 'like' ? 'fill-current' : ''}" />
					</button>
				{/if}
			</div>

			<div class="mt-5">
				{#if now?.live}
					<div class="flex h-6 items-center"><LiveBadge onArt /></div>
				{:else}
					<div class="fs-bar relative h-5" style="--pct:{pct}%">
						<input
							type="range"
							min="0"
							max={shownDuration || 0}
							step="0.1"
							value={shownPosition}
							oninput={(e) => (seekDrag = Number(e.currentTarget.value) * playback.speed)}
							onchange={(e) => {
								const v = Number(e.currentTarget.value) * playback.speed;
								playback.position = v;
								seekDrag = null;
								api.seek(v);
							}}
							aria-label={t('a11y.seek')}
						/>
					</div>
					<div class="flex justify-between text-xs font-medium tabular-nums text-white/50">
						<span>{fmt(shownPosition)}</span>
						<span>-{fmt(shownDuration - shownPosition)}</span>
					</div>
				{/if}
			</div>

			<div class="mt-4 flex items-center justify-between">
				<button
					class="{ctl} {shuffleOn ? '!text-white' : '!text-white/40'}"
					onclick={() => api.toggleShuffle()}
					aria-pressed={shuffleOn}
					aria-label={t(dynamicOn ? 'player.dynamic_shuffle' : 'player.shuffle')}
				>
					<ShuffleMark dynamic={dynamicOn} class="h-5 w-5" />
				</button>
				<button class="{ctl} size-14" onclick={() => api.prevTrack()} aria-label={t('a11y.previous')}>
					<HugeiconsIcon icon={PreviousIcon} class="h-8 w-8 fill-current" />
				</button>
				<button
					class="flex size-16 cursor-pointer items-center justify-center rounded-full text-white transition hover:scale-105 active:scale-95"
					onclick={() => api.togglePause()}
					aria-label={playback.paused ? t('player.play') : t('player.pause')}
				>
					<HugeiconsIcon icon={PauseIcon} altIcon={PlayIcon} showAlt={playback.paused} class="h-12 w-12 fill-current" />
				</button>
				<button class="{ctl} size-14" onclick={() => api.nextTrack()} aria-label={t('a11y.next')}>
					<HugeiconsIcon icon={NextIcon} class="h-8 w-8 fill-current" />
				</button>
				<button
					class="{ctl} {repeat !== 'off' ? '!text-white' : '!text-white/40'}"
					onclick={cycleRepeat}
					aria-pressed={repeat !== 'off'}
					aria-label={t('player.repeat_state', {
						state: repeat === 'off' ? t('player.repeat_off') : repeat === 'one' ? t('player.repeat_one') : t('player.repeat_all')
					})}
				>
					<HugeiconsIcon icon={RepeatIcon} altIcon={RepeatOne01Icon} showAlt={repeat === 'one'} class="h-5 w-5" />
				</button>
			</div>

			<div class="mt-5 flex items-center gap-3 text-white/50" onwheel={wheelVolume}>
				<button class="cursor-pointer transition hover:text-white" onclick={toggleMute} aria-label={playback.volume === 0 ? t('player.unmute') : t('player.mute')}>
					<HugeiconsIcon icon={VolumeLowIcon} altIcon={VolumeMute02Icon} showAlt={playback.volume === 0} class="h-4 w-4" />
				</button>
				<div class="fs-bar relative h-5 flex-1" style="--pct:{playback.volume}%">
					<input
						type="range"
						min="0"
						max="100"
						value={playback.volume}
						oninput={(e) => dragVolume(Number(e.currentTarget.value))}
						onchange={(e) => commitVolume(Number(e.currentTarget.value))}
						aria-label={t('a11y.volume')}
					/>
				</div>
				<HugeiconsIcon icon={VolumeHighIcon} class="h-4 w-4" />
			</div>
		</div>

		<!-- Right: live lyrics, big and white, fading at both edges like Apple's. -->
		{#if showLyrics}
			<div
				class="fs-lyrics flex h-[82vh] min-w-0 flex-col overflow-hidden text-[1.35rem]"
				in:fade={{ duration: 350, delay: 150 }}
				style="mask-image:linear-gradient(to bottom,transparent 0,#000 18%,#000 78%,transparent 100%);-webkit-mask-image:linear-gradient(to bottom,transparent 0,#000 18%,#000 78%,transparent 100%)"
			>
				<LyricsView expanded apple />
			</div>
		{/if}
	</div>
</section>

<style>
	.fs-lyrics {
		--foreground: #fff;
		--muted-foreground: rgb(255 255 255 / 0.5);
		--border: rgb(255 255 255 / 0.12);
		--primary: #fff;
	}
	.fs-blob {
		position: absolute;
		width: 130vmax;
		height: 130vmax;
		object-fit: cover;
		filter: blur(90px) saturate(1.8);
		opacity: 0.85;
		will-change: transform;
	}
	.fs-blob-a {
		left: -40vmax;
		top: -45vmax;
		animation: fs-drift-a 38s ease-in-out infinite alternate;
	}
	.fs-blob-b {
		right: -45vmax;
		bottom: -50vmax;
		transform: rotate(180deg);
		animation: fs-drift-b 46s ease-in-out infinite alternate;
	}
	@keyframes fs-drift-a {
		to {
			transform: translate(18vmax, 14vmax) rotate(40deg) scale(1.15);
		}
	}
	@keyframes fs-drift-b {
		to {
			transform: translate(-16vmax, -12vmax) rotate(140deg) scale(1.1);
		}
	}
	@media (prefers-reduced-motion: reduce) {
		.fs-blob {
			animation: none;
		}
	}
	.fs-grain {
		background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
	}
	.fs-bar input {
		position: absolute;
		inset: 0;
		width: 100%;
		margin: 0;
		-webkit-appearance: none;
		appearance: none;
		background: transparent;
		cursor: pointer;
	}
	.fs-bar input::-webkit-slider-runnable-track {
		height: 6px;
		border-radius: 999px;
		background: linear-gradient(to right, rgb(255 255 255 / 0.85) var(--pct), rgb(255 255 255 / 0.2) var(--pct));
		transition: height 0.18s ease;
	}
	.fs-bar:hover input::-webkit-slider-runnable-track {
		height: 10px;
	}
	.fs-bar input::-webkit-slider-thumb {
		-webkit-appearance: none;
		width: 0;
		height: 0;
	}
</style>

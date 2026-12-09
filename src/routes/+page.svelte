<script lang="ts">
	import GridBackground from '$lib/components/GridBackground.svelte';
	import { onMount } from 'svelte';
	import { prefersReducedMotion } from 'svelte/motion';
	import { scale } from 'svelte/transition';
	import { generate } from 'tool-promptpay';
	import QRCode from 'qrcode';
	import { Moon, Sun, Wallet } from 'lucide-svelte';

	const SITE_URL = 'https://workshop-svelte-half-and-half.vercel.app';
	const YEAR = 2026;
	// tool-promptpay caps the encoded amount at 9,999,999,999.99 THB.
	const MAX_QR_AMOUNT = 9_999_999_999.99;
	const thb = new Intl.NumberFormat('th-TH', { style: 'currency', currency: 'THB' });

	// Use strings for inputs to avoid number/text binding coercion issues.
	let amountStr = $state('200');
	let personStr = $state('2');
	let target = $state('');
	let theme: 'light' | 'dark' = $state('light');
	let hydrated = $state(false);

	let amount = $derived(Number(amountStr) || 0);
	let person = $derived(Number(personStr) || 0);
	let amountValid = $derived(Number.isFinite(amount) && amount > 0);
	let personValid = $derived(Number.isInteger(person) && person >= 1);
	let cleanTarget = $derived(target.replace(/\D/g, '').slice(0, 10));
	let isValidPhone = $derived(/^0\d{9}$/.test(cleanTarget));

	let amountPerPerson = $derived(
		amountValid && personValid ? Math.round((amount / person) * 100) / 100 : 0
	);
	// PromptPay cannot represent an amount below one satang; block instead of
	// silently rendering no QR at all.
	let tooSmall = $derived(amountValid && personValid && amountPerPerson < 0.01);
	let tooLarge = $derived(amountValid && personValid && amountPerPerson > MAX_QR_AMOUNT);
	let canShowQr = $derived(isValidPhone && amountValid && personValid && !tooSmall && !tooLarge);

	// Build the payload only when inputs are valid; generate can throw on bad input.
	let qrPayload = $derived.by(() => {
		if (!canShowQr) return '';
		try {
			return generate({ id: cleanTarget, amount: amountPerPerson });
		} catch {
			return '';
		}
	});

	let qrDataUrl = $state('');
	let qrSvg = $state('');

	// QRCode rendering is async, so render into state whenever the payload changes.
	$effect(() => {
		const payload = qrPayload;
		if (!payload) {
			qrDataUrl = '';
			qrSvg = '';
			return;
		}

		let cancelled = false;

		(async () => {
			try {
				const [dataUrl, svg] = await Promise.all([
					QRCode.toDataURL(payload, { width: 512, margin: 2 }),
					QRCode.toString(payload, { type: 'svg', margin: 2 })
				]);
				if (cancelled) return;
				qrDataUrl = dataUrl;
				qrSvg = svg;
			} catch {
				if (cancelled) return;
				qrDataUrl = '';
				qrSvg = '';
			}
		})();

		return () => {
			cancelled = true;
		};
	});

	async function dataUrlToBlob(dataUrl: string): Promise<Blob> {
		return (await fetch(dataUrl)).blob();
	}

	function triggerDownload(url: string, filename: string) {
		const a = document.createElement('a');
		a.href = url;
		a.download = filename;
		document.body.appendChild(a);
		a.click();
		a.remove();
		// Revoke async so the download has time to start.
		setTimeout(() => URL.revokeObjectURL(url), 1000);
	}

	onMount(() => {
		const saved = localStorage.getItem('theme');
		theme =
			saved === 'dark' || saved === 'light'
				? saved
				: window.matchMedia('(prefers-color-scheme: dark)').matches
					? 'dark'
					: 'light';

		applyTheme(theme);

		const savedAmount = localStorage.getItem('amount');
		const savedPerson = localStorage.getItem('person');
		const savedTarget = localStorage.getItem('target');

		if (savedAmount !== null && /^\d+$/.test(savedAmount)) amountStr = savedAmount;
		if (savedPerson !== null && /^\d+$/.test(savedPerson)) personStr = savedPerson;
		if (savedTarget !== null) target = savedTarget.replace(/\D/g, '').slice(0, 10);

		hydrated = true;
	});

	$effect(() => {
		if (!hydrated) return;
		localStorage.setItem('amount', amountStr);
		localStorage.setItem('person', personStr);
		localStorage.setItem('target', target);
	});

	function applyTheme(value: 'light' | 'dark') {
		document.documentElement.classList.toggle('dark', value === 'dark');
		document
			.querySelector('meta[name="theme-color"]')
			?.setAttribute('content', value === 'dark' ? '#09090b' : '#fafafa');
	}

	function toggleTheme() {
		theme = theme === 'dark' ? 'light' : 'dark';
		localStorage.setItem('theme', theme);
		applyTheme(theme);
	}

	function downloadSVG() {
		if (!qrSvg) return;
		const blob = new Blob([qrSvg], { type: 'image/svg+xml;charset=utf-8;' });
		triggerDownload(URL.createObjectURL(blob), `promptpay-${cleanTarget}.svg`);
	}

	async function downloadPNG() {
		if (!qrDataUrl) return;
		try {
			const blob = await dataUrlToBlob(qrDataUrl);
			triggerDownload(URL.createObjectURL(blob), `promptpay-${cleanTarget}.png`);
		} catch {
			// Data URL decode failure — nothing to download.
		}
	}

	async function shareQR() {
		if (!qrDataUrl) return;
		try {
			const blob = await dataUrlToBlob(qrDataUrl);
			const file = new File([blob], `promptpay-${cleanTarget}.png`, { type: 'image/png' });

			if (navigator.canShare && navigator.canShare({ files: [file] })) {
				try {
					await navigator.share({
						files: [file],
						title: 'PromptPay QR',
						text: `TH: รหัส QR PromptPay สำหรับหมายเลข ${cleanTarget}\nจำนวนเงิน ฿${amountPerPerson.toFixed(2)}\n\nEN: PromptPay QR for phone ${cleanTarget}\nAmount ฿${amountPerPerson.toFixed(2)}`
					});
				} catch (e) {
					// AbortError = user cancelled, ignore. Other errors fall back to download.
					if (e instanceof DOMException && e.name === 'AbortError') return;
					triggerDownload(URL.createObjectURL(blob), `promptpay-${cleanTarget}.png`);
				}
			} else {
				// Fallback desktop: download
				triggerDownload(URL.createObjectURL(blob), `promptpay-${cleanTarget}.png`);
			}
		} catch {
			// Invalid payload — nothing to share.
		}
	}
</script>

<svelte:head>
	<title>Half & Half | PromptPay</title>
	<meta
		name="description"
		content="Half & Half แอปคนละครึ่งสำหรับคำนวณจำนวนเงินต่อคนและสร้าง PromptPay QR Code แบบง่ายๆ รองรับดาวน์โหลด PNG และ SVG"
	/>
	<meta
		name="keywords"
		content="PromptPay, คนละครึ่ง, QR Code, คำนวณเงิน, download QR, generate QR, ไทย"
	/>
	<meta name="author" content="netpramad" />
	<meta name="robots" content="index, follow" />

	<!-- Open Graph -->
	<meta property="og:title" content="Half & Half | PromptPay" />
	<meta
		property="og:description"
		content="แอปคนละครึ่งสำหรับคำนวณจำนวนเงินต่อคนและสร้าง PromptPay QR Code แบบง่ายๆ"
	/>
	<meta property="og:type" content="website" />
	<meta property="og:url" content="{SITE_URL}/" />
	<meta property="og:site_name" content="Half & Half" />
	<meta property="og:locale" content="th_TH" />
	<meta property="og:image" content="{SITE_URL}/og.png" />
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="630" />
	<meta property="og:image:alt" content="Half & Half — คำนวณเงินต่อคนและสร้าง PromptPay QR" />
	<link rel="canonical" href="{SITE_URL}/" />

	<!-- Twitter Card -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="Half & Half | PromptPay" />
	<meta
		name="twitter:description"
		content="คำนวณจำนวนเงินต่อคนและสร้าง PromptPay QR Code ดาวน์โหลด PNG/SVG"
	/>
	<meta name="twitter:image" content="{SITE_URL}/og.png" />

	<!-- JSON-LD Structured Data -->
	<script type="application/ld+json">
		{
			"@context": "https://schema.org",
			"@type": "WebApplication",
			"name": "Half & Half",
			"url": "https://workshop-svelte-half-and-half.vercel.app/",
			"description": "แอปคนละครึ่งสำหรับคำนวณจำนวนเงินต่อคนและสร้าง PromptPay QR Code แบบง่ายๆ รองรับ PNG และ SVG",
			"applicationCategory": "FinanceApplication",
			"operatingSystem": "Web"
		}
	</script>
</svelte:head>

<main
	class="relative flex min-h-dvh items-center justify-center overflow-hidden bg-zinc-50 p-4 text-zinc-900 transition-colors duration-200 motion-reduce:transition-none dark:bg-zinc-950 dark:text-zinc-100"
>
	<GridBackground />
	<div
		class="relative z-10 w-full max-w-md rounded-xl border border-zinc-300 bg-white shadow-sm transition-colors duration-200 motion-reduce:transition-none dark:border-zinc-800 dark:bg-zinc-900"
	>
		<div class="space-y-6 p-6">
			<header class="flex items-center justify-between gap-2">
				<div class="flex min-w-0 items-center gap-2">
					<Wallet class="size-5 shrink-0" aria-hidden="true" />
					<h1
						class="text-base font-semibold tracking-tight whitespace-nowrap uppercase sm:text-lg"
						lang="en"
					>
						Half &amp; Half
					</h1>
					<span
						class="hidden shrink-0 rounded-full border border-zinc-300 px-2 py-0.5 text-xs whitespace-nowrap text-zinc-500 min-[360px]:inline-flex dark:border-zinc-700 dark:text-zinc-400"
					>
						คนละครึ่ง
					</span>
				</div>

				<button
					type="button"
					onclick={toggleTheme}
					aria-label={`Switch to ${theme === 'dark' ? 'light' : 'dark'} mode`}
					class="inline-flex size-11 shrink-0 items-center justify-center rounded-md border border-zinc-300 text-zinc-600 transition-colors hover:bg-zinc-100 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-500 motion-reduce:transition-none dark:border-zinc-700 dark:text-zinc-300 dark:hover:bg-zinc-800"
				>
					<Sun class="hidden h-4 w-4 dark:block" aria-hidden="true" />
					<Moon class="h-4 w-4 dark:hidden" aria-hidden="true" />
				</button>
			</header>

			<!-- Amount -->
			<div class="space-y-2">
				<label for="amount" class="text-sm text-zinc-600 dark:text-zinc-300">
					<span lang="en">Amount</span>
					<span class="text-xs text-zinc-600 dark:text-zinc-400">(จำนวนเงิน)</span>
				</label>
				<input
					id="amount"
					type="text"
					inputmode="numeric"
					pattern="[0-9]*"
					value={amountStr}
					oninput={(e) => {
						const input = e.currentTarget;
						amountStr = input.value.replace(/\D/g, '');
						input.value = amountStr;
					}}
					aria-invalid={!amountValid}
					aria-describedby={!amountValid ? 'amount-error' : undefined}
					class="w-full rounded-md border border-zinc-400 bg-white px-3 py-2 text-sm focus:border-blue-500 focus:ring-2 focus:ring-blue-500 focus:outline-none aria-invalid:border-red-500 dark:border-zinc-600 dark:bg-zinc-800 dark:aria-invalid:border-red-400"
				/>
				{#if !amountValid}
					<p id="amount-error" role="alert" class="text-xs text-red-600 dark:text-red-400">
						กรุณาใส่จำนวนเงินมากกว่า 0
					</p>
				{/if}
			</div>

			<!-- People -->
			<div class="space-y-2">
				<label for="people" class="text-sm text-zinc-600 dark:text-zinc-300">
					<span lang="en">Number of People</span>
					<span class="text-xs text-zinc-600 dark:text-zinc-400">(จำนวนคน)</span>
				</label>
				<input
					id="people"
					type="text"
					inputmode="numeric"
					pattern="[0-9]*"
					value={personStr}
					oninput={(e) => {
						const input = e.currentTarget;
						personStr = input.value.replace(/\D/g, '');
						input.value = personStr;
					}}
					aria-invalid={!personValid}
					aria-describedby={!personValid ? 'people-error' : undefined}
					class="w-full rounded-md border border-zinc-400 bg-white px-3 py-2 text-sm focus:border-blue-500 focus:ring-2 focus:ring-blue-500 focus:outline-none aria-invalid:border-red-500 dark:border-zinc-600 dark:bg-zinc-800 dark:aria-invalid:border-red-400"
				/>
				{#if !personValid}
					<p id="people-error" role="alert" class="text-xs text-red-600 dark:text-red-400">
						กรุณาใส่จำนวนคนตั้งแต่ 1 ขึ้นไป
					</p>
				{/if}
			</div>

			<!-- Phone -->
			<div class="space-y-2">
				<label for="phone" class="text-sm text-zinc-600 dark:text-zinc-300">
					<span lang="en">PromptPay Phone</span>
				</label>
				<div class="flex justify-between text-xs">
					<span id="phone-help" class="text-zinc-600 dark:text-zinc-400">
						(ใส่เบอร์โทรศัพท์ 10 หลัก ขึ้นต้นด้วย 0)
					</span>
					<span
						aria-hidden="true"
						class={isValidPhone
							? 'text-green-700 dark:text-green-400'
							: 'text-zinc-600 dark:text-zinc-400'}
					>
						{cleanTarget.length}/10
					</span>
				</div>
				<input
					id="phone"
					type="tel"
					inputmode="numeric"
					autocomplete="tel"
					pattern="[0-9]*"
					maxlength={10}
					value={target}
					oninput={(e) => {
						const input = e.currentTarget;
						target = input.value.replace(/\D/g, '').slice(0, 10);
						input.value = target;
					}}
					placeholder="08xxxxxxxx"
					class="w-full rounded-md border border-zinc-400 bg-white px-3 py-2 text-sm focus:border-blue-500 focus:ring-2 focus:ring-blue-500 focus:outline-none aria-invalid:border-red-500 dark:border-zinc-600 dark:bg-zinc-800 dark:aria-invalid:border-red-400"
					aria-invalid={cleanTarget.length === 10 && !isValidPhone}
					aria-describedby="phone-help{cleanTarget.length === 10 && !isValidPhone
						? ' phone-error'
						: ''}"
				/>
				{#if cleanTarget.length === 10 && !isValidPhone}
					<p id="phone-error" role="alert" class="text-xs text-red-600 dark:text-red-400">
						เบอร์ PromptPay ต้องขึ้นต้นด้วย 0
					</p>
				{/if}
			</div>

			{#if tooSmall}
				<p
					role="status"
					class="rounded-md border border-amber-200 bg-amber-50 px-3 py-2 text-xs text-amber-800 dark:border-amber-900 dark:bg-amber-950/40 dark:text-amber-300"
				>
					ยอดต่อคนต่ำกว่า ฿0.01 — เพิ่มจำนวนเงิน หรือลดจำนวนคน
				</p>
			{:else if tooLarge}
				<p
					role="status"
					class="rounded-md border border-amber-200 bg-amber-50 px-3 py-2 text-xs text-amber-800 dark:border-amber-900 dark:bg-amber-950/40 dark:text-amber-300"
				>
					ยอดต่อคนเกินขีดจำกัดของ PromptPay QR (สูงสุด 9,999,999,999.99 บาท)
				</p>
			{/if}

			{#if canShowQr && qrDataUrl}
				<div
					class="space-y-4 text-center"
					in:scale={prefersReducedMotion.current ? { duration: 0 } : { start: 0.95, duration: 200 }}
				>
					<p class="text-xs tracking-wide text-zinc-500 uppercase dark:text-zinc-300">
						<span lang="en">Amount per person</span>
						<span class="text-zinc-600 dark:text-zinc-400">(จำนวนเงินต่อคน)</span>
					</p>
					<p class="text-xl font-bold tabular-nums min-[360px]:text-2xl" aria-live="polite">
						{thb.format(amountPerPerson)}
					</p>

					<div class="flex justify-center">
						<div
							class="rounded-lg border border-zinc-300 bg-white p-3 shadow-sm dark:border-zinc-700"
						>
							<img
								src={qrDataUrl}
								alt={`PromptPay QR for phone ${cleanTarget}, amount ${thb.format(amountPerPerson)}`}
								class="size-48"
							/>
						</div>
					</div>
				</div>

				<div class="flex flex-wrap justify-center gap-2">
					<button
						type="button"
						onclick={downloadPNG}
						aria-label="Download QR as PNG"
						class="inline-flex min-h-11 items-center justify-center rounded-md bg-zinc-900 px-2.5 text-xs font-medium whitespace-nowrap text-white transition-colors hover:bg-zinc-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-500 motion-reduce:transition-none sm:min-h-9 dark:bg-zinc-100 dark:text-zinc-900 dark:hover:bg-zinc-300"
					>
						<span lang="en">Download PNG</span>
					</button>

					<button
						type="button"
						onclick={downloadSVG}
						aria-label="Download QR as SVG"
						class="inline-flex min-h-11 items-center justify-center rounded-md border border-zinc-300 px-2.5 text-xs font-medium whitespace-nowrap text-zinc-700 transition-colors hover:bg-zinc-100 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-500 motion-reduce:transition-none sm:min-h-9 dark:border-zinc-700 dark:text-zinc-300 dark:hover:bg-zinc-800"
					>
						<span lang="en">Download SVG</span>
					</button>
					<button
						type="button"
						onclick={shareQR}
						aria-label="Share QR Code"
						class="inline-flex min-h-11 items-center justify-center rounded-md border border-zinc-300 px-2.5 text-xs font-medium whitespace-nowrap text-zinc-700 transition-colors hover:bg-zinc-100 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-500 motion-reduce:transition-none sm:min-h-9 dark:border-zinc-700 dark:text-zinc-300 dark:hover:bg-zinc-800"
					>
						<span lang="en">Share QR</span>
					</button>
				</div>
			{/if}

			<footer class="space-y-1">
				<p class="text-center text-xs text-zinc-500 dark:text-zinc-400">
					ประมวลผลในเบราว์เซอร์ · ข้อมูลเก็บไว้ในเครื่องนี้
				</p>
				<p class="text-center text-xs text-zinc-500 dark:text-zinc-400">
					<span lang="en">netpramad &copy; {YEAR} All rights reserved</span>
				</p>
			</footer>
		</div>
	</div>
</main>

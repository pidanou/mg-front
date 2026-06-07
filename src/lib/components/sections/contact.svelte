<script lang="ts">
	import { Input } from '$lib/components/ui/input/index.js';
	import { Button } from '$lib/components/ui/button/index.js';
	import { Label } from '$lib/components/ui/label/index.js';
	import Mail from 'lucide-svelte/icons/mail';
	import { Textarea } from '$lib/components/ui/textarea/index.js';
	import { cn } from '$lib/utils/cn';
	import Instagram from 'lucide-svelte/icons/instagram';
	import Linkedin from 'lucide-svelte/icons/linkedin';

	let typingMail = $state(false);
	let typingName = $state(false);
	let typingMessage = $state(false);
	let submitting = $state(false);
	let submitted = $state(false);
	let error = $state(false);

	async function handleSubmit(e: SubmitEvent) {
		e.preventDefault();
		submitting = true;
		error = false;
		const form = e.target as HTMLFormElement;
		const data = new FormData(form);
		try {
			const res = await fetch('https://api.web3forms.com/submit', { method: 'POST', body: data });
			if (res.ok) {
				submitted = true;
			} else {
				error = true;
			}
		} catch {
			error = true;
		} finally {
			submitting = false;
		}
	}
</script>

<div class="relative h-full w-full px-20 pb-12 pt-6">
	<div class="m-auto flex h-full flex-col items-center justify-center gap-3">
		<div class="flex w-full flex-col items-center justify-center gap-8 2xl:w-1/2">
			<div class="text-center text-5xl font-bold">
				<span class="font-black text-[#74a49d]">Contactez-moi!</span>
			</div>
			<p class="text-center text-base font-semibold text-gray-500">Je réponds généralement sous 48h.</p>
			<div class="flex flex-row items-center justify-center gap-6">
				<a
					href="https://www.instagram.com/mathildeguerei/"
					target="_blank"
					aria-label="Aller vers la page Instagram"
					><Instagram class="h-10 w-10 hover:text-[#74a49d]" /></a
				>
				<a
					href="https://www.linkedin.com/in/mathilde-guer-6089b91b9/"
					target="_blank"
					aria-label="Aller vers la page Linkedin"
					><Linkedin class="h-10 w-10 hover:text-[#74a49d]" /></a
				>
			</div>
			<div class="w-1/2 border-b-4 border-[#74a49d] 2xl:w-1/4"></div>

			{#if submitted}
				<div class="flex flex-col items-center gap-4 text-center">
					<div class="text-6xl">🎵</div>
					<p class="text-2xl font-bold text-[#74a49d]">Message envoyé !</p>
					<p class="text-lg font-semibold text-gray-600">Merci pour votre message. Je vous répondrai dans les plus brefs délais.</p>
				</div>
			{:else}
				<form
					class="flex w-full flex-col items-center gap-6"
					onsubmit={handleSubmit}
				>
					<input type="hidden" name="access_key" value="be70568c-8ec8-4e56-b91a-ff7ed0054c7e" />
					<div
						class="flex w-full grow flex-col items-start justify-start gap-6 2xl:flex-row 2xl:gap-20"
					>
						<div class="flex w-full flex-col gap-1.5">
							<Label
								for="name"
								class={cn('text-lg font-semibold 2xl:text-2xl', typingName ? 'text-[#74a49d]' : '')}
								>Nom</Label
							>
							<Input
								id="name"
								class="focus:ring-none placeholder:lg rounded-none border-0 border-b-4 border-gray-300 p-0 text-sm focus:border-[#74a49d] 2xl:text-2xl 2xl:placeholder:text-2xl"
								type="text"
								name="name"
								required
								onfocus={() => { typingName = true; }}
								onblur={() => { typingName = false; }}
							/>
						</div>
						<div class="flex w-full flex-col gap-1.5">
							<Label
								for="email"
								class={cn('text-lg font-semibold 2xl:text-2xl', typingMail ? 'text-[#74a49d]' : '')}
								>Email</Label
							>
							<Input
								id="email"
								class="focus:ring-none rounded-none border-0 border-b-4 border-gray-300 p-0 text-sm placeholder:text-lg focus:border-[#74a49d] 2xl:text-2xl 2xl:placeholder:text-2xl"
								type="email"
								name="email"
								required
								onfocus={() => { typingMail = true; }}
								onblur={() => { typingMail = false; }}
							/>
						</div>
					</div>
					<div class="flex w-full flex-col gap-1.5 text-2xl">
						<Label
							for="message"
							class={cn('text-lg font-semibold 2xl:text-2xl', typingMessage ? 'text-[#74a49d]' : '')}
							>Message</Label
						>
						<Textarea
							id="message"
							class="focus:ring-none rounded-none border-0 border-b-4 border-gray-300 p-0 text-sm placeholder:text-lg focus:border-[#74a49d] 2xl:text-2xl 2xl:placeholder:text-2xl"
							name="message"
							required
							onfocus={() => { typingMessage = true; }}
							onblur={() => { typingMessage = false; }}
						/>
					</div>
					{#if error}
						<p class="text-sm font-semibold text-red-500">Une erreur est survenue. Veuillez réessayer.</p>
					{/if}
					<Button type="submit" class="w-fit bg-[#74a49d] text-white hover:bg-[#5d8d87]" disabled={submitting}>
						<Mail class="mr-2 size-4" />
						{submitting ? 'Envoi en cours…' : 'Envoyer'}
					</Button>
				</form>
			{/if}
		</div>
	</div>
</div>

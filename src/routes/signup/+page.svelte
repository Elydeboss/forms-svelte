<script lang="ts">
	import 'carbon-components-svelte/css/all.css';

	import { Form, FormGroup, Select, SelectItem, Button } from 'carbon-components-svelte';
	import { TextInput } from 'carbon-components-svelte';
	import { Link } from 'carbon-components-svelte';

	let username = '';
	function handleNext() {
		if (!username.trim()) {
			alert('Please enter your username');
			return;
		}
		// TODO: navigate to password step / submit
		alert('Next clicked: ' + username);
	}

	function handlePasskey() {
		alert('passkey');
	}
</script>

<main class="bg-black" id="cover">
	<div class="w-full max-w-[600px] rounded-md bg-[#1e1e1e] p-8 text-white">
		<div class="mb-24 flex items-center">
			<div class="rounded bg-[#3d70b2] pr-3 font-bold text-white">JW.ORG</div>
			<h1 class="text-2xl font-light">Create Account</h1>
		</div>

		<!-- Form -->
		<div>
			<div class="p-2">
				<h5 class="m-6">personal Email Address</h5>
				<TextInput
					bind:value={username}
					id="username"
					labelText=""
					placeholder="Enter your username"
					class="rounded p-4"
				/>
			</div>

			<div class="m-4">
				<Button
					kind="primary"
					class="w-full border-[#78a9ff] text-[#78a9ff]"
					on:click={handlePasskey}
				>
					Use a Passkey to Log In
				</Button>
			</div>
		</div>
	</div>
</main>

<style>
	.p-8 {
		padding: 2rem;
	}
	.pr-3 {
		padding: 20px 10px;
		margin-right: 1.5rem;
	}
	.m-4 {
		margin-top: 2rem;
	}
	.m-6 {
		margin: 0.8rem;
	}

	.bg-black {
		padding: 30px;
		padding-bottom: 0;
		min-height: 100vh;
		display: flex;
		justify-content: center;
		place-items: center;
	}
</style>

<script>
	// U 2. vežbi zameniti ovaj URL adresom dobijenom sa Render-a
	const API_URL = 'https://dashboard.render.com/web/srv-dcqovoijnfac7386f6kg/deploys/dep-dcqovoqjnfac7386f74g?r=2026-12-30%4023%3A11%3A35%7E2026-12-30%4023%3A14%3A47';

	/** @type {{ id: number, title: string, done: boolean, priority?: string }[]} */
let tasks = $state([]);
	let newTitle = $state('');
	let newPriority = $state('medium');
	let loading = $state(true);
	let errorMsg = $state('');

	async function loadTasks() {
		try {
			const res = await fetch(API_URL);
			if (!res.ok) throw new Error('Greška pri učitavanju');
			tasks = await res.json();
		} catch (err) {
			errorMsg = 'Nije moguće povezati se sa PHP API-jem. Proverite da li server radi.';
		} finally {
			loading = false;
		}
	}

	/** @param {SubmitEvent} e */
async function addTask(e) {
		e.preventDefault();
		if (!newTitle.trim()) return;

		try {
			const res = await fetch(API_URL, {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({
					title: newTitle,
					priority: newPriority
				})
			});

			if (!res.ok) {
				throw new Error('Greška pri dodavanju zadatka');
			}

			const created = await res.json();
			tasks = [...tasks, created];
			newTitle = '';
			newPriority = 'medium';
		} catch (err) {
			errorMsg = 'Greška pri slanju zadatka!';
		}
	}

	$effect(() => {
		loadTasks();
	});
</script>

<main style="max-width: 500px; margin: 2rem auto; font-family: sans-serif;">
	<h1>Timski Task Board (Svelte 5 + PHP)</h1>

	<form onsubmit={addTask} style="display: flex; gap: 0.5rem; margin-bottom: 1.5rem;">
		<input
			type="text"
			bind:value={newTitle}
			placeholder="Unesite novi zadatak..."
			style="flex: 1; padding: 0.5rem;"
		/>

		<select bind:value={newPriority} style="padding: 0.5rem;">
			<option value="low">Nizak prioritet</option>
			<option value="medium">Srednji prioritet</option>
			<option value="high">Visok prioritet</option>
		</select>

		<button type="submit" style="padding: 0.5rem 1rem; cursor: pointer;">
			Dodaj
		</button>
	</form>

	{#if errorMsg}
		<p style="color: red;">{errorMsg}</p>
	{/if}

	{#if loading}
		<p>Učitavanje zadataka...</p>
	{:else}
		<ul style="list-style: none; padding: 0;">
			{#each tasks as task (task.id)}
				<li style="padding: 0.75rem; border-bottom: 1px solid #ddd;">
					{task.done ? '✅' : '⏳'} {task.title}

					<span style="margin-left: 0.5rem; font-size: 0.85rem; color: #555;">
						Prioritet: {task.priority ?? 'medium'}
					</span>
				</li>
			{/each}
		</ul>
	{/if}
</main>
<script>
	import { onMount } from 'svelte';

	let todoItem = $state('');
	let todoList = $state([]);
	let activeFilter = $state('all');
	let ready = $state(false);

	onMount(() => {
		try {
			const saved = localStorage.getItem('toodoo-tasks');
			if (saved) {
				const parsed = JSON.parse(saved);
				todoList = parsed.map((item) => ({ ...item, id: item.id ?? crypto.randomUUID() }));
			}
		} catch (error) {
			console.warn('Could not load saved tasks.', error);
		}
		ready = true;
	});

	let remaining = $derived(todoList.filter((item) => !item.done).length);
	let completed = $derived(todoList.filter((item) => item.done).length);
	let progress = $derived(todoList.length ? Math.round((completed / todoList.length) * 100) : 0);
	let visibleTasks = $derived(
		todoList.filter((item) => {
			if (activeFilter === 'active') return !item.done;
			if (activeFilter === 'completed') return item.done;
			return true;
		})
	);

	function saveTasks() {
		if (typeof localStorage !== 'undefined') {
			localStorage.setItem('toodoo-tasks', JSON.stringify(todoList));
		}
	}

	function addItem(event) {
		event.preventDefault();
		const text = todoItem.trim();
		if (!text) return;
		todoList = [...todoList, { id: crypto.randomUUID(), text, done: false }];
		todoItem = '';
		saveTasks();
	}

	function toggleItem(id) {
		todoList = todoList.map((item) => item.id === id ? { ...item, done: !item.done } : item);
		saveTasks();
	}

	function removeItem(id) {
		todoList = todoList.filter((item) => item.id !== id);
		saveTasks();
	}

	function clearCompleted() {
		todoList = todoList.filter((item) => !item.done);
		saveTasks();
	}
</script>

<section class="todo-card" aria-label="To-do list">
	<div class="card-topline">
		<div>
			<p class="section-label">YOUR TASK LIST</p>
			<h2>Today's focus</h2>
		</div>
		<div class="date-chip">✦ &nbsp; KEEP GOING</div>
	</div>

	<form class="add-form" onsubmit={addItem}>
		<label class="sr-only" for="todo-item">Add a task</label>
		<input id="todo-item" type="text" name="todo-item" placeholder="What needs to get done?" bind:value={todoItem} maxlength="120" autocomplete="off" />
		<button class="add-button" type="submit" disabled={!todoItem.trim()}>Add task <span aria-hidden="true">＋</span></button>
	</form>

	<div class="progress-area">
		<div class="progress-copy"><span>DAILY PROGRESS</span><strong>{progress}%</strong></div>
		<div class="progress-track" role="progressbar" aria-label="Task completion" aria-valuenow={progress} aria-valuemin="0" aria-valuemax="100">
			<div class="progress-fill" style={`width: ${progress}%`}></div>
		</div>
		<p class="remaining-copy">{remaining === 0 ? (todoList.length ? 'Everything is complete. Nicely done!' : 'Add a task to get started.') : `${remaining} ${remaining === 1 ? 'task' : 'tasks'} left to tackle`}</p>
	</div>

	<div class="list-heading">
		<h3>My tasks <span>{todoList.length}</span></h3>
		<div class="filters" aria-label="Filter tasks">
			{#each [{ value: 'all', label: 'All' }, { value: 'active', label: 'Active' }, { value: 'completed', label: 'Done' }] as filter}
				<button type="button" class:chosen={activeFilter === filter.value} onclick={() => activeFilter = filter.value} aria-pressed={activeFilter === filter.value}>{filter.label}</button>
			{/each}
		</div>
	</div>

	{#if !ready}
		<p class="empty-state">Loading your tasks…</p>
	{:else if visibleTasks.length === 0}
		<div class="empty-state">
			<div class="empty-icon">✧</div>
			<p>{todoList.length === 0 ? 'Your list is clear.' : `No ${activeFilter} tasks right now.`}</p>
			<span>{todoList.length === 0 ? 'Add your first task above and make a start.' : 'Try another filter to see your tasks.'}</span>
		</div>
	{:else}
		<ul class="task-list">
			{#each visibleTasks as item (item.id)}
				<li class:task-done={item.done}>
					<label class="task-label">
						<input type="checkbox" checked={item.done} onchange={() => toggleItem(item.id)} />
						<span class="custom-check" aria-hidden="true">✓</span>
						<span class="task-text">{item.text}</span>
					</label>
					<button class="delete-button" type="button" aria-label={`Remove ${item.text}`} onclick={() => removeItem(item.id)}>×</button>
				</li>
			{/each}
		</ul>
	{/if}

	{#if completed > 0}
		<div class="list-footer"><span>{completed} completed</span><button type="button" onclick={clearCompleted}>Clear completed</button></div>
	{/if}
</section>

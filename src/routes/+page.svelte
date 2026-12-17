<svelte:head>
	<title>TooDoo — Your daily tasks</title>
	<meta name="description" content="A simple, thoughtful space to organize your day." />
</svelte:head>

<script>
	import TodoApp from './TodoApp.svelte';
</script>

<main class="page-shell">
	<header class="page-header">
		<div class="brand-mark" aria-hidden="true">✳</div>
		<p class="eyebrow">A LITTLE MORE ORGANIZED</p>
		<h1>Make room for<br /><span>what matters.</span></h1>
		<p class="intro">A simple place to collect your thoughts and get things done.</p>
	</header>
	<TodoApp />
	<footer>ONE THING AT A TIME <span>✦</span></footer>
</main>

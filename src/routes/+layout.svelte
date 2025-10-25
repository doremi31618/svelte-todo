<script lang="ts">
	import '../app.css';

	let { children } = $props();
</script>

<div class="min-h-screen bg-gray-100 text-gray-800"> 
	{@render children?.()}
</div>
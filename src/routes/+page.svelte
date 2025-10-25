<script lang="ts">

	type Todo = {
		id: string;
		text: string;
		completed: boolean;
	};

	let todos: Todo[] = [];
	let inputField: string = '';

	function addTodo(text: string, completed = false) {
		todos = [...todos, {
			id: crypto.randomUUID(),
			text,
			completed
		}];
	}

	function clearInputField() {
		inputField = "";
	}

	function toggleTodo(id: string) {
		todos = todos.map(todo => {
			if (todo.id === id) {
				return {...todo, completed: !todo.completed};
			}
			return todo;
		});
	}

	function deleteTodo(id: string) {
		todos = todos.filter(todo => todo.id !== id);
	}

	function changeTodo(id: string, text: string) {
		todos = todos.map(todo => {
			if (todo.id === id) {
				return {...todo, text};
			}
			return todo;
		});
	}

	function initializeTodoApp(){
		const mockTodos = [
			{ id: 1, text: 'Buy groceries', completed: false },
			{ id: 2, text: 'Finish project', completed: true },
			{ id: 3, text: 'Call mom', completed: false },
		];
		mockTodos.forEach(todo => addTodo(todo.text, todo.completed));
	}
	initializeTodoApp();
</script>

<div class="max-w-md mx-auto p-4">
	<div class="flex items-center justify-start">
		<input type="text" name="input field" id="" bind:value={inputField}>
		<button on:click={() => {addTodo(inputField); clearInputField()}}>Add Todo</button>
	</div>
	
	

	<!-- toggle todo list -->
	{#if todos.length == 0}
		<p class="text-center text-gray-500">No todos found</p>
	{:else}
			{#each todos as todo}
			<div class="flex items-center justify-start">
				<input type="checkbox" checked={todo.completed} on:change={() => toggleTodo(todo.id)}/>
				<input type="text" class="text-lg" on:change={(e) => changeTodo(todo.id, e.target.value)} value={todo.text}>
				<button on:click={() => deleteTodo(todo.id)}>Delete</button>
			</div>
		{/each}
	{/if}

	

</div>

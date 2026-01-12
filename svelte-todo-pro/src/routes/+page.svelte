<script lang="ts">
  type Filter = 'all' | 'active' | 'done';

  type Todo = {
    id: string;
    text: string;
    done: boolean;
    createdAt: number;
  };

  const STORAGE_KEY = 'todo-pro-v1';

  let input = '';
  let filter: Filter = 'all';
  let todos: Todo[] = [];

  // Load from localStorage on mount (browser only)
  import { onMount } from 'svelte';
  onMount(() => {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) todos = JSON.parse(raw);
    } catch {
      // ignore
    }
  });

  // Save whenever todos changes (browser only)
  $: if (typeof window !== 'undefined') {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(todos));
  }

  $: remaining = todos.filter((t) => !t.done).length;
  $: doneCount = todos.filter((t) => t.done).length;

  $: filtered =
    filter === 'all'
      ? todos
      : filter === 'active'
        ? todos.filter((t) => !t.done)
        : todos.filter((t) => t.done);

  function addTodo() {
    const text = input.trim();
    if (!text) return;

    todos = [
      {
        id: crypto.randomUUID(),
        text,
        done: false,
        createdAt: Date.now()
      },
      ...todos
    ];
    input = '';
  }

  function toggleTodo(id: string) {
    todos = todos.map((t) => (t.id === id ? { ...t, done: !t.done } : t));
  }

  function deleteTodo(id: string) {
    todos = todos.filter((t) => t.id !== id);
  }

  function clearDone() {
    todos = todos.filter((t) => !t.done);
  }

  function clearAll() {
    todos = [];
  }

  function handleKeydown(e: KeyboardEvent) {
    if (e.key === 'Enter') addTodo();
    if (e.key === 'Escape') input = '';
  }
</script>

<main class="wrap">
  <section class="card">
    <header class="header">
      <div>
        <h1>To-Do Pro</h1>
        <p class="sub">Fast tasks, clean UI, saved automatically.</p>
      </div>

      <div class="pill">
        <span class="dot" />
        <span>{remaining} left</span>
      </div>
    </header>

    <div class="addRow">
      <input
        class="input"
        placeholder="Add a task… (Enter to add)"
        bind:value={input}
        on:keydown={handleKeydown}
        maxlength="80"
        aria-label="Add a task"
      />
      <button class="btn" on:click={addTodo} disabled={input.trim().length === 0}>
        Add
      </button>
    </div>

    <div class="toolbar">
      <div class="filters">
        <button class:active={filter === 'all'} on:click={() => (filter = 'all')}>All</button>
        <button class:active={filter === 'active'} on:click={() => (filter = 'active')}>Active</button>
        <button class:active={filter === 'done'} on:click={() => (filter = 'done')}>Done</button>
      </div>

      <div class="counts">
        <span>{doneCount} done</span>
        <span class="sep">•</span>
        <span>{todos.length} total</span>
      </div>
    </div>

    {#if todos.length === 0}
      <div class="empty">
        <p>No tasks yet.</p>
        <span>Add one above to get rolling.</span>
      </div>
    {:else}
      <ul class="list">
        {#each filtered as t (t.id)}
          <li class="item" class:done={t.done}>
            <button class="check" on:click={() => toggleTodo(t.id)} aria-label="Toggle done">
              {#if t.done}
                ✓
              {/if}
            </button>

            <div class="text" title={t.text}>{t.text}</div>

            <button class="trash" on:click={() => deleteTodo(t.id)} aria-label="Delete">
              ✕
            </button>
          </li>
        {/each}
      </ul>

      <footer class="footer">
        <button class="link" on:click={clearDone} disabled={doneCount === 0}>
          Clear done
        </button>
        <button class="link danger" on:click={clearAll} disabled={todos.length === 0}>
          Clear all
        </button>
      </footer>
    {/if}
  </section>
</main>

<style>
  :global(body) {
    margin: 0;
    font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
    background:
      radial-gradient(1200px 600px at 20% 10%, #1b2a4a 0%, transparent 60%),
      radial-gradient(900px 500px at 90% 20%, #1b4a3a 0%, transparent 55%),
      #0b1020;
    color: #e9ecf1;
  }

  .wrap {
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 24px;
  }

  .card {
    width: min(760px, 100%);
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 18px;
    padding: 22px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.45);
    backdrop-filter: blur(10px);
  }

  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
    margin-bottom: 14px;
  }

  h1 {
    font-size: 22px;
    margin: 0;
    letter-spacing: 0.2px;
  }

  .sub {
    margin: 6px 0 0;
    color: rgba(233, 236, 241, 0.72);
    font-size: 14px;
  }

  .pill {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    padding: 8px 12px;
    border-radius: 999px;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(255, 255, 255, 0.06);
    font-weight: 700;
    font-size: 13px;
  }

  .dot {
    width: 10px;
    height: 10px;
    border-radius: 999px;
    background: #22c55e;
    box-shadow: 0 0 0 4px rgba(34, 197, 94, 0.18);
  }

  .addRow {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 10px;
    margin-top: 8px;
  }

  .input {
    border-radius: 14px;
    padding: 12px 12px;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(0, 0, 0, 0.22);
    color: #e9ecf1;
    outline: none;
    font-size: 15px;
    transition: border-color 150ms ease, box-shadow 150ms ease;
  }

  .input:focus {
    border-color: rgba(59, 130, 246, 0.75);
    box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.18);
  }

  .btn {
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(255, 255, 255, 0.10);
    color: #e9ecf1;
    padding: 10px 14px;
    border-radius: 12px;
    cursor: pointer;
    font-weight: 800;
    transition: transform 120ms ease, background 120ms ease, border-color 120ms ease;
  }

  .btn:hover {
    transform: translateY(-1px);
    background: rgba(255, 255, 255, 0.14);
    border-color: rgba(255, 255, 255, 0.20);
  }

  .btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    transform: none;
  }

  .toolbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 14px;
    margin-top: 12px;
  }

  .filters {
    display: inline-flex;
    gap: 8px;
    padding: 6px;
    border-radius: 999px;
    border: 1px solid rgba(255, 255, 255, 0.12);
    background: rgba(255, 255, 255, 0.05);
  }

  .filters button {
    border: none;
    background: transparent;
    color: rgba(233, 236, 241, 0.8);
    padding: 8px 10px;
    border-radius: 999px;
    cursor: pointer;
    font-weight: 800;
    font-size: 13px;
    transition: background 120ms ease, color 120ms ease;
  }

  .filters button:hover {
    background: rgba(255, 255, 255, 0.08);
    color: rgba(233, 236, 241, 0.95);
  }

  .filters button.active {
    background: rgba(59, 130, 246, 0.22);
    color: #e9ecf1;
  }

  .counts {
    font-size: 13px;
    color: rgba(233, 236, 241, 0.7);
    display: inline-flex;
    align-items: center;
    gap: 8px;
    white-space: nowrap;
  }

  .sep {
    opacity: 0.6;
  }

  .empty {
    margin-top: 18px;
    padding: 18px;
    border-radius: 16px;
    border: 1px dashed rgba(255, 255, 255, 0.18);
    color: rgba(233, 236, 241, 0.8);
    text-align: center;
  }

  .empty p {
    margin: 0;
    font-weight: 900;
  }

  .empty span {
    display: block;
    margin-top: 6px;
    font-size: 14px;
    color: rgba(233, 236, 241, 0.65);
  }

  .list {
    margin: 14px 0 0;
    padding: 0;
    list-style: none;
    display: grid;
    gap: 10px;
  }

  .item {
    display: grid;
    grid-template-columns: auto 1fr auto;
    align-items: center;
    gap: 10px;
    padding: 12px;
    border-radius: 16px;
    border: 1px solid rgba(255, 255, 255, 0.12);
    background: rgba(255, 255, 255, 0.05);
    transition: transform 120ms ease, background 120ms ease, border-color 120ms ease;
    animation: pop 140ms ease-out;
  }

  .item:hover {
    transform: translateY(-1px);
    background: rgba(255, 255, 255, 0.07);
    border-color: rgba(255, 255, 255, 0.18);
  }

  @keyframes pop {
    from {
      transform: translateY(4px);
      opacity: 0.6;
    }
    to {
      transform: translateY(0px);
      opacity: 1;
    }
  }

  .check {
    width: 32px;
    height: 32px;
    border-radius: 999px;
    border: 1px solid rgba(255, 255, 255, 0.18);
    background: rgba(0, 0, 0, 0.18);
    color: #e9ecf1;
    display: grid;
    place-items: center;
    cursor: pointer;
    font-weight: 900;
    transition: transform 120ms ease, background 120ms ease, border-color 120ms ease;
  }

  .check:hover {
    transform: scale(1.03);
    background: rgba(34, 197, 94, 0.10);
    border-color: rgba(34, 197, 94, 0.25);
  }

  .text {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    font-size: 15px;
    font-weight: 700;
  }

  .item.done .text {
    text-decoration: line-through;
    opacity: 0.55;
  }

  .trash {
    width: 32px;
    height: 32px;
    border-radius: 999px;
    border: 1px solid rgba(255, 255, 255, 0.18);
    background: rgba(0, 0, 0, 0.18);
    color: rgba(233, 236, 241, 0.9);
    cursor: pointer;
    font-weight: 900;
    transition: transform 120ms ease, background 120ms ease, border-color 120ms ease;
  }

  .trash:hover {
    transform: scale(1.03);
    background: rgba(239, 68, 68, 0.14);
    border-color: rgba(239, 68, 68, 0.25);
  }

  .footer {
    display: flex;
    justify-content: flex-end;
    gap: 14px;
    margin-top: 14px;
  }

  .link {
    border: none;
    background: transparent;
    color: rgba(233, 236, 241, 0.75);
    cursor: pointer;
    font-weight: 900;
    padding: 6px 4px;
  }

  .link:hover {
    color: rgba(233, 236, 241, 0.95);
    text-decoration: underline;
  }

  .link.danger:hover {
    color: #ef4444;
  }

  .link:disabled {
    opacity: 0.4;
    cursor: not-allowed;
    text-decoration: none;
  }
</style>

<script>
  import { onMount } from "svelte";
  import { getUsers, createUser, updateUser, deleteUser } from "./lib/api.js";
  import UserCard from "./lib/components/UserCard.svelte";
  import UserForm from "./lib/components/UserForm.svelte";
  import "./app.css";

  let users = $state([]);
  let loading = $state(true);
  let error = $state("");

  let showModal = $state(false);
  let editingUser = $state(null);

  onMount(async () => {
    await fetchUsers();
  });

  async function fetchUsers() {
    loading = true;
    try {
      users = await getUsers();
    } catch (e) {
      error = "حدث خطأ أثناء جلب البيانات";
      console.error(e);
    } finally {
      loading = false;
    }
  }

  function openAddModal() {
    editingUser = null;
    showModal = true;
  }

  function openEditModal(user) {
    editingUser = { ...user };
    showModal = true;
  }

  async function handleSubmit(userData) {
    try {
      if (editingUser) {
        const updated = await updateUser(editingUser.id, userData);
        users = users.map((u) => (u.id === updated.id ? updated : u));
      } else {
        const created = await createUser(userData);
        users = [created, ...users];
      }
      showModal = false;
    } catch (e) {
      alert("حدث خطأ أثناء الحفظ");
    }
  }

  async function handleDelete(id) {
    try {
      await deleteUser(id);
      users = users.filter((u) => u.id !== id);
    } catch (e) {
      alert("حدث خطأ أثناء الحذف");
    }
  }
</script>

<main class="container">
  <header class="header">
    <div>
      <h1>إدارة المستخدمين</h1>
      <p>إدارة وتتبع أعضاء الفريق والمستخدمين</p>
    </div>
    <button class="btn btn-primary" onclick={openAddModal}>
      <span>+</span> إضافة مستخدم
    </button>
  </header>

  {#if loading}
    <div class="loading">جاري التحميل...</div>
  {:else if error}
    <div class="error">{error}</div>
  {:else}
    <div class="user-grid">
      {#each users as user (user.id)}
        <UserCard {user} onEdit={openEditModal} onDelete={handleDelete} />
      {/each}
    </div>
    {#if users.length === 0}
      <div class="empty-state">لا يوجد مستخدمين حالياً</div>
    {/if}
  {/if}

  {#if showModal}
    <div
      class="modal-backdrop"
      onclick={() => (showModal = false)}
      aria-hidden="true"
    >
      <div
        class="modal-content"
        onclick={(e) => e.stopPropagation()}
        aria-hidden="true"
      >
        <UserForm
          user={editingUser}
          onSubmit={handleSubmit}
          onCancel={() => (showModal = false)}
        />
      </div>
    </div>
  {/if}
</main>

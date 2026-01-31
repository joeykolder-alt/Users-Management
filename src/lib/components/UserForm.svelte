<script>
    let { user = null, onSubmit, onCancel } = $props();

    let name = $state(user?.name || "");
    let email = $state(user?.email || "");
    let avatar = $state(user?.avatar || "");

    function handleSubmit(e) {
        e.preventDefault();
        if (onSubmit) {
            onSubmit({ name, email, avatar });
        }
    }
</script>

<div class="user-form">
    <h2>{user ? "تعديل مستخدم" : "إضافة مستخدم جديد"}</h2>
    <form onsubmit={handleSubmit}>
        <div class="form-group">
            <label for="name">الاسم</label>
            <input
                type="text"
                id="name"
                bind:value={name}
                placeholder="أدخل الاسم بالكامل"
                required
            />
        </div>
        <div class="form-group">
            <label for="email">البريد الإلكتروني</label>
            <input
                type="email"
                id="email"
                bind:value={email}
                placeholder="example@domain.com"
                required
            />
        </div>
        <div class="form-group">
            <label for="avatar">رابط الصورة (Avatar)</label>
            <input
                type="url"
                id="avatar"
                bind:value={avatar}
                placeholder="https://example.com/image.jpg"
            />
        </div>
        <div class="form-actions">
            <button type="button" class="btn btn-secondary" onclick={onCancel}
                >إلغاء</button
            >
            <button type="submit" class="btn btn-primary"
                >{user ? "تحديث" : "إضافة"}</button
            >
        </div>
    </form>
</div>

<style>
    .user-form {
        padding: 1rem;
    }
    h2 {
        margin-top: 0;
        margin-bottom: 1.5rem;
        font-size: 1.5rem;
        color: var(--text-primary);
    }
    .form-group {
        margin-bottom: 1.25rem;
    }
    label {
        display: block;
        margin-bottom: 0.5rem;
        font-weight: 500;
        color: var(--text-secondary);
    }
    input {
        width: 100%;
        padding: 0.75rem;
        border: 1px solid var(--border-color);
        border-radius: 0.5rem;
        background: var(--bg-secondary);
        color: var(--text-primary);
        font-size: 1rem;
        transition:
            border-color 0.2s,
            box-shadow 0.2s;
    }
    input:focus {
        outline: none;
        border-color: var(--primary-color);
        box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
    }
    .form-actions {
        display: flex;
        justify-content: flex-end;
        gap: 1rem;
        margin-top: 2rem;
    }
</style>

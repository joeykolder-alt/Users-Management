<script>
    let { user, onEdit, onDelete } = $props();

    // Fallback image if avatar is missing or invalid
    const fallbackImage = `https://ui-avatars.com/api/?name=${encodeURIComponent(user.name)}&background=random&size=128`;

    function handleEdit() {
        if (onEdit) onEdit(user);
    }

    function handleDelete() {
        if (onDelete) onDelete(user.id);
    }
</script>

<div class="user-card glass-card">
    <div class="card-image">
        <img
            src={user.avatar || fallbackImage}
            alt={user.name}
            class="avatar"
            onerror={(e) => {
                e.currentTarget.src = fallbackImage;
            }}
        />
    </div>
    <div class="card-info">
        <h3>{user.name}</h3>
        <p class="email">{user.email || "لا يوجد بريد إلكتروني"}</p>
    </div>
    <div class="card-actions">
        <button class="btn-icon btn-edit" onclick={handleEdit} title="تعديل">
            <span>✏️</span> تعديل
        </button>
        <button class="btn-icon btn-delete" onclick={handleDelete} title="حذف">
            <span>🗑️</span> حذف
        </button>
    </div>
</div>

<style>
    .user-card {
        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;
        padding: 1.5rem;
        transition:
            transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1),
            box-shadow 0.3s;
    }
    .user-card:hover {
        transform: translateY(-8px);
        box-shadow: 0 12px 24px rgba(0, 0, 0, 0.2);
    }
    .avatar {
        width: 80px;
        height: 80px;
        border-radius: 50%;
        object-fit: cover;
        border: 3px solid var(--primary-color);
        margin-bottom: 1rem;
        background: var(--bg-secondary);
    }
    h3 {
        margin: 0;
        font-size: 1.25rem;
        font-weight: 600;
        color: var(--text-primary);
    }
    .email {
        font-size: 0.875rem;
        color: var(--text-secondary);
        margin: 0.25rem 0 1.5rem 0;
    }
    .card-actions {
        display: flex;
        gap: 0.75rem;
        width: 100%;
        justify-content: center;
    }
    .btn-icon {
        flex: 1;
        padding: 0.5rem;
        border-radius: 0.5rem;
        font-size: 0.9rem;
        cursor: pointer;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 0.5rem;
        transition: all 0.2s;
        border: none;
    }
    .btn-edit {
        background: rgba(37, 99, 235, 0.1);
        color: var(--primary-color);
    }
    .btn-edit:hover {
        background: var(--primary-color);
        color: white;
    }
    .btn-delete {
        background: rgba(239, 68, 68, 0.1);
        color: var(--danger-color);
    }
    .btn-delete:hover {
        background: var(--danger-color);
        color: white;
    }
</style>

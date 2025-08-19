# 🔥 Advanced Usage

Laravel Livewire DataTable menyediakan banyak opsi konfigurasi agar tabel bisa sesuai kebutuhan. Berikut adalah penjelasan lengkap dari semua fitur penting.

---

## 1. Model
Properti `model` adalah **Eloquent Model** yang menjadi sumber data tabel.  

```php
'model' => User::class
```

Contoh:  
```php
return view('livewire.users-table', [
    'model' => User::class,
]);
```

Data akan otomatis diambil dari `App\Models\User`.

---

## 2. Columns
Properti `columns` menentukan **kolom yang akan ditampilkan** beserta labelnya.

```php
'columns' => [
    'id' => 'ID',
    'name' => 'Name',
    'email' => 'Email',
    'created_at' => 'Created At'
]
```

- Key = nama field atau relasi (`department.name`)  
- Value = judul kolom yang akan ditampilkan di tabel  

---

## 3. Searchable
Properti `searchable` adalah daftar kolom yang bisa dicari dengan input pencarian.  

```php
'searchable' => ['name', 'email']
```

Jika user mengetik di search bar, maka pencarian hanya dilakukan pada field `name` dan `email`.

---

## 4. Relationship Columns
Kamu bisa menampilkan **kolom dari relasi** model.  

```php
'columns' => [
    'id' => 'ID',
    'name' => 'Name',
    'department.name' => 'Department', // kolom dari relasi belongsTo
    'roles.name' => 'Role',            // kolom dari relasi many-to-many
]
```

Data akan otomatis di-*join* agar bisa ditampilkan dan disortir.

---

## 5. Unsortable
Jika ada kolom yang tidak perlu bisa di-*sort*, tambahkan ke `unsortable`.  

```php
'unsortable' => ['actions']
```

Contohnya, kolom `actions` (Edit/Delete button) tidak cocok untuk sorting.

---

## 6. Custom Columns
Properti `customColumns` digunakan untuk membuat **custom cell template**.  

```php
'customColumns' => [
    'actions' => 'components.table.actions'
]
```

Lalu buat file blade view `resources/views/components/table/actions.blade.php`:

```blade
<div class="flex space-x-2">
    <button wire:click="$dispatch('user-edit', { id: {{ $item->id }} })"
            class="text-blue-600 hover:text-blue-800">
        ✏️
    </button>
    <button wire:click="$dispatch('user-delete', { id: {{ $item->id }} })"
            class="text-red-600 hover:text-red-800">
        🗑️
    </button>
</div>
```

Di dalam view ini kamu punya akses ke:
- `$item` → instance model (misalnya `User`)  
- `$value` → nilai kolom  

---

## 7. Theme
Dengan `theme`, kamu bisa menambahkan **class Tailwind khusus** per kolom atau global.  

Contoh menambahkan style untuk kolom tertentu:  

```blade
<livewire:livewire-datatable
    :model="$model"
    :columns="$columns"
    :searchable="$searchable"
    :unsortable="$unsortable"
    :custom-columns="$customColumns"
    :theme="[
        'td_description' => 'w-[32rem] !whitespace-normal cell-description',
        'td_actions' => 'text-right',
    ]" />
```

- `td_description` → class tambahan untuk kolom `description`  
- `td_actions` → class tambahan untuk kolom `actions`  

⚡ Column-specific classes (`td_columnname`) selalu ditambahkan di atas `td` default class, sehingga kamu tetap bisa mempertahankan style dasar + menambahkan modifikasi sesuai kebutuhan.

---

## 8. Event Handling
Gunakan **event** untuk menangani aksi di tabel.  

```php
#[On('user-edit')]
public function editUser($id)
{
    $user = User::find($id);
    // logic edit
}

#[On('user-delete')]
public function deleteUser($id)
{
    User::find($id)?->delete();
}
```

---

## ✅ Kesimpulan
- `model` → sumber data  
- `columns` → daftar kolom tabel  
- `searchable` → kolom yang bisa dicari  
- `unsortable` → kolom yang tidak bisa diurutkan  
- `customColumns` → kolom dengan template custom  
- `theme` → styling per kolom & global  

Dengan kombinasi fitur ini, kamu bisa membangun DataTable yang **dinamis, interaktif, dan sesuai kebutuhan aplikasi**.  

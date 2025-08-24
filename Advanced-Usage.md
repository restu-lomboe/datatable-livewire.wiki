# 🔥 Advanced Usage

Laravel Livewire DataTable provides many configuration options to make the table fit your needs.  
Here’s a complete explanation of all main features.

---

## 1. Model
The `model` property is the **Eloquent Model** used as the data source.

```php
'model' => User::class
```

Example:
```php
return view('livewire.users-table', [
    'model' => User::class,
]);
```

---

## 2. Columns
The `columns` property defines **which fields will be displayed** and their labels.

```php
'columns' => [
    'id' => 'ID',
    'name' => 'Name',
    'email' => 'Email',
    'created_at' => 'Created At'
]
```

- Key = field or relationship name (`department.name`)  
- Value = label shown in the table header  

---

## 3. Searchable
The `searchable` property is an array of fields that can be searched.

```php
'searchable' => ['name', 'email']
```

When users type in the search bar, the search will only run on `name` and `email` fields.

---

## 4. Relationship Columns
You can display **columns from relationships**.

```php
'columns' => [
    'id' => 'ID',
    'name' => 'Name',
    'department.name' => 'Department', // belongsTo relation
    'roles.name' => 'Role',            // many-to-many relation
]
```

The data will be automatically joined to display and sort properly.

---

## 5. Unsortable
If a column should not be sortable, add it to `unsortable`.

```php
'unsortable' => ['actions']
```

For example, the `actions` column (Edit/Delete buttons) should not be sortable.

---

## 6. Custom Columns
The `customColumns` property allows **custom cell templates**.

```php
'customColumns' => [
    'actions' => 'components.table.actions'
]
```

Then create a Blade view at `resources/views/components/table/actions.blade.php`:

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

Inside the view you have access to:
- `$item` → the model instance (e.g., `User`)  
- `$value` → the column value  

---

## 7. Theme
With the `theme` property, you can add **Tailwind classes** globally or per column.

Example with column-specific classes:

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

- `td_description` → extra classes for the `description` column  
- `td_actions` → extra classes for the `actions` column  

⚡ Column-specific classes (`td_columnname`) are applied in addition to the default `td` classes, giving you fine-grained control while keeping consistent base styling.

---

## 8. Event Handling
Use **events** to handle actions in the table.

```php
#[On('user-edit')]
public function editUser($id)
{
    $user = User::find($id);
    // edit logic here
}

#[On('user-delete')]
public function deleteUser($id)
{
    User::find($id)?->delete();
}
```

### Custom Query

1. add query scope on the model::class

```php
use Illuminate\Database\Eloquent\Builder;

public function scopeActive(Builder $query) : Builder
{
    return $query->where('status', true);
}
```

2. Define scope column views:

```php
public function render()
{
    return view('livewire.users-table', [
        'model' => User::class,
        'scope' => 'active'
        'columns' => [
            'no' => '#',
            'name' => 'Name',
            'email' => 'Email',
            'created_at' => 'Created At'
        ],
        'searchable' => ['name', 'email']
    ]);
}
```

3. create scope on the blade view:

```blade
 <livewire:livewire-datatable
    :model="$model"
    :scope="$scope"
    :columns="$columns"
    :searchable="$searchable" />
```

---

## ✅ Summary

Here's a quick reference of all available features and how they work together:

### **Core Parameters**

- **`model`** → Your Eloquent model class (data source)

  ```php
  'model' => User::class
  ```

- **`scope`** → Apply custom query constraints using model scopes

  ```php
  'scope' => 'active' // Uses User::scopeActive()
  ```

- **`columns`** → Define which fields to display and their labels

  ```php
  'columns' => [
    'no' => '#',
    'name' => 'Full Name',
    'department.name' => 'Department' // Relationship data
  ]
  ```

- **`searchable`** → Make specific fields searchable via the search input

  ```php
  'searchable' => ['name', 'email', 'department.name']
  ```

- **`unsortable`** → Prevent sorting on certain columns (like actions)

  ```php
  'unsortable' => ['actions', 'avatar']
  ```

- **`customColumns`** → Use custom Blade templates for rich cell content

  ```php
  'customColumns' => [
      'status' => 'components.table.status-badge',
      'actions' => 'components.table.action-buttons'
  ]
  ```

- **`theme`** → Customize styling globally or per-column
  ```php
  'theme' => [
      'table' => 'min-w-full divide-y divide-gray-200',
      'td_actions' => 'text-right w-24'
  ]
  ```

### **Complete Example**

```php
<livewire:livewire-datatable
    :model="User::class"
    scope="active"
    :columns="[
        'no' => '#',
        'name' => 'Name',
        'department.name' => 'Department',
        'status' => 'Status',
        'actions' => 'Actions'
    ]"
    :searchable="['name', 'department.name']"
    :unsortable="['actions']"
    :custom-columns="[
        'status' => 'components.table.status-badge',
        'actions' => 'components.table.user-actions'
    ]"
    :theme="['td_actions' => 'text-right']" />
```

By combining these features, you can build a **dynamic, interactive, and highly customizable DataTable** that handles everything from simple listings to complex data presentations with custom actions, relationship data, and beautiful styling.

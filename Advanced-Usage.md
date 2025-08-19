# Advanced Usage

## Relationship Columns
```php
'columns' => [
    'id' => '#',
    'name' => 'Name',
    'department.name' => 'Department',
    'roles.name' => 'Role',
]
```

## Custom Cell Templates
1. Define custom column in component:
```php
'customColumns' => [
    'actions' => 'components.table.actions'
]
```

2. Create Blade view (`resources/views/components/table/actions.blade.php`):
```blade
<div class="flex space-x-2">
  <button wire:click="$dispatch('user-edit', { id: {{ $item->id }} })">✏️</button>
</div>
```

3. Handle event in Livewire:
```php
#[On('user-edit')]
public function editUser($id) { 
  // code update user 
}
```

👉 Mark action columns as `unsortable` to avoid sorting issues.

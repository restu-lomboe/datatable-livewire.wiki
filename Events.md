# Events

The DataTable dispatches events for interactivity.

## Example

```blade
<button wire:click="$dispatch('user-delete', { id: {{ $item->id }} })">🗑️</button>
```

## Listen in Component

```php
#[On('user-delete')]
public function deleteUser($id) {
    // delete user
}
```

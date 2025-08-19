# Quickstart

## Create a Livewire Component
```php
use App\Models\User;
use Livewire\Component;

class UsersTable extends Component
{
    public function render()
    {
        return view('livewire.users-table', [
            'model' => User::class,
            'columns' => [
                'id' => '#',
                'name' => 'Name',
                'email' => 'Email',
                'created_at' => 'Created At'
            ],
            'searchable' => ['name', 'email']
        ]);
    }
}
```

## Create a Blade View
```blade
<livewire:livewire-datatable
    :model="$model"
    :columns="$columns"
    :searchable="$searchable" />
```

✅ That’s it! You now have a fully functional DataTable with search, sorting, and pagination.

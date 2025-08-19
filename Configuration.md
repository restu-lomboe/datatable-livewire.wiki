# Configuration

This package provides a configuration file at `config/livewire-datatable.php`.

## Default Theme Example
```php
return [
    'theme' => [
        'wrapper' => 'w-full',
        'table_wrapper' => 'overflow-x-auto rounded-lg shadow',
        'table' => 'min-w-full divide-y divide-gray-200',
        'search_wrapper' => 'mb-4 flex items-center',
        'search_input' => 'rounded-md border-gray-300 shadow-sm',
        'th' => 'px-6 py-3 bg-gray-50 text-left',
        'th_sort_button' => 'group inline-flex items-center',
        'tbody' => 'divide-y divide-gray-200',
        'tr' => 'hover:bg-gray-50',
        'td' => 'px-6 py-4 whitespace-nowrap',
        'empty_wrapper' => 'text-center py-10',
        'empty_text' => 'text-gray-500',
        'pagination_wrapper' => 'mt-4',
    ],
];
```

You can fully customize these classes to fit your design system.
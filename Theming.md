# Theming

The package ships with a beautiful Tailwind-based default theme, but you can override everything.

## Column-specific Classes
```php
return [
    'theme' => [
        'td_id' => 'font-mono text-gray-500',
        'td_actions' => 'text-right space-x-2',
    ]
];
```

## Dark Mode
Simply enable Tailwind dark mode:
```html
<html class="dark">
```

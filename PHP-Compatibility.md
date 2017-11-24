# PHP Compatibility

## Expressions

### RHS of byref assignments cannot be an invocation expression.

```php
// Generates an E_NOTICE message.
$a =& f();
```

### The `instanceof` operator is non-associative, like it's supposed to be.

```php
$a instanceof A instanceof B;  // Works!
```

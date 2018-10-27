These are intentional differences from the PHP specification.

## Expressions

### The `instanceof` operator is non-associative, like it's supposed to be.

**Before:**

PHP always returns `false` since a boolean is never an instance of a type.

```php
$a instanceof A instanceof B;  // Works!
```

**After:**

An error is generated if an operand is preceeded and followed by an `instanceof`
operator.

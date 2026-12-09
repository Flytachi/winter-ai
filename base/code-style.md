# Code style: how code is formatted

The formatting rules that hold in any class of a project: a controller, a service, an
entity, a request. How each kind of class is built — `conventions.md`.

**These are the author's usual habits, not the only right way.** Where the project already
formats code differently, follow the project.

## The file

No `declare(strict_types=1);`: a file starts with `<?php` and `namespace`.

## Comments

**A comment is written only when it tells what the code does not show:** why this way and
not another; a constraint; a trap. There is no point in retelling the code — red is not
labelled "red".

```php
/** The CRUD of products. */                                   // ✗ the class name says it
final class ProductService

/** The product, or null. */                                    // ✗ the signature says it
public function find(int $id): ?Product
```

```php
// The keys after: they fold the history, which must add up first.   // ✓ why this order
$problems = $this->problems($versions, $rows) ?: $this->refusedKeys($versions, $rows);
```

Annotations for the IDE and analysers are not retelling, they stay: `@throws`,
`@extends Repository<Product>`, array types (`@return list<Product>`).

**When a method returns a collection or a wrapper, the element type is always written:**
the signature says only `array` or `WrapResult`, and only the annotation knows what is
inside. Without it the IDE does not suggest the element's properties, and the reader does
not know whether those are entities or a `Dto`.

```php
/** @return WrapResult<OrderListItem> */
public function list(int $page, int $size): WrapResult

/** @return list<Product> */
public function findLowStock(): array
```

## Attributes

**A property's attributes go on their own lines above it, one per line**, as annotations in
Java:

```php
#[Autowired]
private ProductService $service;
```

not on one line with the property:

```php
#[Autowired] private ProductService $service;   // ✗
```

The same for a property declared in the constructor — each attribute on its own line:

```php
public function __construct(
    #[Required]
    #[NotBlank]
    #[Size(2, 120)]
    public readonly string $name,
) {
}
```

**A method parameter's attributes stay on the parameter's line**, as in Java
(`@PathVariable Long id`):

```php
public function show(#[PathVariable] int $id): ResponseEntity
```

## Calls

Wrapping is decided by **meaning and length**, not by the argument being a call.

**A short nested call of the same logic — on one line:**

```php
$this->repo->delete(Qb::eq('id', $id));
$this->repo->update($model, Qb::eq('id', $id));
return ResponseEntity::ok($product);
```

**Different logic in one expression — the inner call on its own line.** A response that
wraps a service call is two different things:

```php
return ResponseEntity::ok(
    $this->service->list($page, $size)
);
```

**A nested call made of several parts — the parts on their own lines**, the opening
brackets stay together:

```php
$this->repo->delete(Qb::and(
    Qb::eq('id', $id),
    Qb::eq('is_public', false),
));
```

Several arguments, one of them a call — each on its own line, a comma after the last:

```php
return Wrapper::paginator(
    $this->repo->orderBy('id DESC'),
    limit: $size,
    page: $page,
);
```

## Arrays

**An array of several elements — on several lines:** each element on its own line, a comma
after the last:

```php
return [
    'name' => $request->name,
    'price' => $request->price,
    'stock' => $request->stock,
];
```

not

```php
return ['name' => $request->name, 'price' => $request->price, 'stock' => $request->stock];   // ✗
```

**One element — on one line:**

```php
return ResponseEntity::notFound(['message' => "Product {$id} not found"]);
```

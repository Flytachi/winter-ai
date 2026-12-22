# Conventions: how the code is written

How code is written in a Winter project: names, the shape of each kind of class, how
everything is wired together. Where a class goes — `architecture.md`; what already exists —
`knowledge-base.md`; how code is formatted — `code-style.md`.

**These are the author's usual patterns, not the only right way.** Where the project already
does it differently, follow the project. The examples show the shape, they do not cover every
case: load, locking, edge cases — the developer and the assistant decide them for the task at
hand. Each pattern comes with its reason: knowing the reason, you can see when it does not
fit.

## A reference CRUD

One whole example — a product: create, read, list, update, delete. Five files, one per
layer, in the order they are written. Under each — briefly why it is so; in detail — in the
section it links to. A new entity with a CRUD is written after this example, unless the
project does it otherwise.

| File | What is in it |
| --- | --- |
| `Entities/Product.php` | the table, and how a product looks in a response |
| `Repositories/ProductRepository.php` | the entity, its table and its database tied together |
| `Requests/Products/ProductRequest.php` | what comes in to create and to update, and its checks |
| `Services/ProductService.php` | reading, writing and the rules |
| `Controllers/ProductController.php` | the routes and the response codes |

### The entity

```php
#[Table]
class Product implements JsonSerializable
{
    #[BigId]
    public ?int $id = null;

    #[Varchar(120)]
    public string $name;

    #[Decimal(12, 2)]
    public string $price;

    #[Integer]
    public int $stock = 0;

    #[Timestamp]
    #[DefaultVal('CURRENT_TIMESTAMP')]
    public ?string $created_at = null;

    public function jsonSerialize(): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'price' => $this->price,
            'stock' => $this->stock,
            'createdAt' => $this->created_at ? new DateTimeImmutable($this->created_at)->format(DATE_ATOM) : null
        ];
    }
}
```

- The properties are the columns, in `snake_case`; the response is in `camelCase` (see
  [Names](#names)).
- `id` and `created_at` are `null`: the database fills them.
- Money — `Decimal` and a string; a date in the response — ISO 8601.
- In detail — "Entities and repositories", "Responses".

### The repository

```php
#[Singleton]
/** @extends Repository<Product> */
class ProductRepository extends Repository
{
    public static string $table = 'products';
    protected string $entityClassName = Product::class;
    protected string $dbConfigClassName = MainDbConfig::class;
}
```

Empty — simple queries are written in the service. A method of its own comes when a query
repeats or is complex ("Where a query lives").

### The request

```php
final readonly class ProductRequest
{
    public function __construct(
        #[NotBlank]
        #[Size(2, 120)]
        public string $name,

        #[Regex('/^\d{1,10}(\.\d{1,2})?$/', message: 'must be an amount, e.g. 19.90')]
        public string $price,

        #[PositiveOrZero]
        public int $stock = 0
    ) {
    }
}
```

- One request to create and to update: the fields are the same.
- The request checks the shape of the data; whether the record exists and may be changed —
  the service checks.
- In detail — "Requests and validation".

### The service

```php
#[Singleton]
final class ProductService
{
    #[Autowired]
    private ProductRepository $repo;

    /** @return WrapResult<Product> */
    public function list(int $page, int $size): WrapResult
    {
        return Wrapper::paginator(
            $this->repo->orderBy('id DESC'),
            limit: $size,
            page: $page
        );
    }

    public function find(int $id): ?Product
    {
        return $this->repo->findById($id);
    }

    /** @throws NotFoundException */
    public function get(int $id): Product
    {
        return $this->find($id) ?? throw new NotFoundException("Product {$id} not found");
    }

    public function create(ProductRequest $request): Product
    {
        $model = new Product();
        $model->name = $request->name;
        $model->price = $request->price;
        $model->stock = $request->stock;
        $model->id = $this->repo->insert($model);
        return $this->get((int) $model->id);
    }

    /** @throws NotFoundException */
    public function update(int $id, ProductRequest $request): Product
    {
        $model = $this->get($id);
        $model->name = $request->name;
        $model->price = $request->price;
        $model->stock = $request->stock;
        $this->repo->update($model, Qb::eq('id', $id));
        return $this->get($id);
    }

    /** @throws NotFoundException|ClientError */
    public function delete(int $id): void
    {
        $this->get($id);
        $this->mustHaveNoOrders($id);
        $this->repo->delete(Qb::eq('id', $id));
    }

    /** @throws ClientError */
    private function mustHaveNoOrders(int $id): void
    {
        $hasOrders = OrderRepository::instance()
            ->where(Qb::eq('product_id', $id))
            ->exists();
        if ($hasOrders) {
            throw new ClientError("Product {$id} has orders and cannot be deleted");
        }
    }
}
```

- `get()` — when the record must be there (`404` if not); `find()` — when "not there" is an
  ordinary answer.
- Create and update through the entity; after the write — `get()`, to return what the
  database filled in.
- Delete — `get()` first (`404`), then the rule. Orders refer to a product: without the rule
  the database would refuse by itself (the foreign key), but the answer would be a `500`
  with the database's error text. The rule gives a `409` with a clear text.
- The orders are checked through `OrderRepository::instance()`, not through `OrderService`:
  `OrderService` already depends on `ProductService`, and a dependency back would close a
  circle. Another one's repository is taken only for a query.
- In detail — "Services".

### The controller

```php
#[RequestMapping('products')]
class ProductController extends Controller
{
    #[Autowired]
    private ProductService $service;

    #[GetMapping]
    public function list(
        #[RequestParam, Min(1)] int $page = 1,
        #[RequestParam, Min(1), Max(100)] int $size = 20
    ): ResponseEntity {
        return ResponseEntity::ok(
            $this->service->list($page, $size)
        );
    }

    #[GetMapping('{id:\d+}')]
    public function show(#[PathVariable] int $id): ResponseEntity
    {
        return ResponseEntity::ok(
            $this->service->get($id)
        );
    }

    #[PostMapping]
    public function create(#[RequestJson, Valid] ProductRequest $request): ResponseEntity
    {
        return ResponseEntity::created(
            $this->service->create($request)
        );
    }

    #[PutMapping('{id:\d+}')]
    public function update(
        #[PathVariable] int $id,
        #[RequestJson, Valid] ProductRequest $request
    ): ResponseEntity {
        return ResponseEntity::ok(
            $this->service->update($id, $request)
        );
    }

    #[DeleteMapping('{id:\d+}')]
    public function delete(#[PathVariable] int $id): ResponseEntity
    {
        $this->service->delete($id);
        return ResponseEntity::noContent();
    }
}
```

- Thin: take, hand to the service, return the response with its code.
- A list without filters — `page` and `size` through `#[RequestParam]`. Once there are
  filters — a request class of its own from the query ("The filters of a list").
- In detail — "Controllers", "Response codes".

### What the API answers

`POST /products` with `{"name": "Tea cup", "price": "3.20", "stock": 12}` — `201`:

```json
{
  "id": 25,
  "name": "Tea cup",
  "price": "3.20",
  "stock": 12,
  "createdAt": "2026-12-22T13:59:42+00:00"
}
```

`GET /products/24` — `200`, the same view. `PUT /products/24` — `200`, the product after the
change.

`GET /products?page=1&size=2` — `200`:

```json
{
  "meta": {
    "current": 1,
    "size": 2,
    "total": 2,
    "pages": 1,
    "previous": null,
    "next": null
  },
  "data": [
    {
      "id": 24,
      "name": "Tea cup",
      "price": "3.50",
      "stock": 10,
      "createdAt": "2026-12-22T13:59:31+00:00"
    },
    {
      "id": 1,
      "name": "Lab mug",
      "price": "4.50",
      "stock": 10,
      "createdAt": "2026-12-09T20:11:45+00:00"
    }
  ]
}
```

`POST /products` with `{"name": "", "price": "abc"}` — `422`:

```json
{
  "code": 422,
  "message": "Validation failed",
  "errors": {
    "name": ["must not be blank", "size must be between 2 and 120"],
    "price": ["must be an amount, e.g. 19.90"]
  }
}
```

`GET /products/999999` — `404`:

```json
{ "code": 404, "message": "Product 999999 not found" }
```

`DELETE /products/1`, the product has orders — `409`:

```json
{ "code": 409, "message": "Product 1 has orders and cannot be deleted" }
```

`DELETE /products/24` — `204`, no body.

## Names

### camelCase in code, snake_case at the database

| Layer | Style | Example |
| --- | --- | --- |
| Tables, columns, SQL | snake_case | `product_id` |
| An entity — its properties are the columns | snake_case | `$model->product_id` |
| Variables, parameters, request properties | camelCase | `$productId`, `$request->productId` |
| The JSON the API takes | camelCase | `{"productId": 1}` |

**The border is in the service:** that is where the request's fields are moved into the
entity, and where the style of the name changes.

```php
final class OrderRequest
{
    public function __construct(
        #[Positive]
        public readonly int $productId,
        // …
    ) {
    }
}
```

```php
$model = new Order();
$model->product_id = $request->productId;
$model->quantity = $request->quantity;
```

Not `public readonly int $product_id` in a request: snake_case is only for what matches a
column.

Query-string parameters the kernel matches by itself: `#[RequestParam] int $pageSize` takes
`?pageSize=`, `?page_size=` and `?page-size=`.

## Controllers

**A controller is thin:** it takes the request, calls the service, returns the response.
No "found or not" checks, no conditions, no logic — that is the service's job. One action —
one line:

```php
#[RequestMapping('products')]
class ProductController extends Controller
{
    #[Autowired]
    private ProductService $service;

    #[GetMapping]
    public function list(
        #[RequestParam, Min(1)] int $page = 1,
        #[RequestParam, Min(1), Max(100)] int $size = 20
    ): ResponseEntity {
        return ResponseEntity::ok(
            $this->service->list($page, $size)
        );
    }

    #[GetMapping('{id:\d+}')]
    public function show(#[PathVariable] int $id): ResponseEntity
    {
        return ResponseEntity::ok(
            $this->service->get($id)
        );
    }

    #[PostMapping]
    public function create(#[RequestJson, Valid] ProductRequest $request): ResponseEntity
    {
        return ResponseEntity::created(
            $this->service->create($request)
        );
    }

    #[PutMapping('{id:\d+}')]
    public function update(#[PathVariable] int $id, #[RequestJson, Valid] ProductRequest $request): ResponseEntity
    {
        return ResponseEntity::ok(
            $this->service->update($id, $request)
        );
    }

    #[DeleteMapping('{id:\d+}')]
    public function delete(#[PathVariable] int $id): ResponseEntity
    {
        $this->service->delete($id);
        return ResponseEntity::noContent();
    }
}
```

- The response is a `ResponseEntity`: `ok()` (200), `created()` (201), `noContent()` (204).
- The controller does not build a `404` or other errors: the service throws them, the
  kernel builds the response (see [Errors](#errors)).
- The request body is a `…Request` class with `#[RequestJson, Valid]`: it reaches the
  method already validated.

## Requests and validation

### The request class

A request is a `final` class in `Requests/` with `public readonly` fields in the
constructor. Validation attributes sit on the field itself, each on its own line. Fields are
camelCase (see [Names](#names)).

```php
final class ProductRequest
{
    public function __construct(
        #[NotBlank]
        #[Size(2, 120)]
        public readonly string $name,

        #[Regex('/^\d{1,10}(\.\d{1,2})?$/', message: 'must be an amount, e.g. 19.90')]
        public readonly string $price,

        #[PositiveOrZero]
        public readonly int $stock = 0
    ) {
    }
}
```

The controller takes it with `#[RequestJson, Valid]`. It reaches the method already
validated; when validation fails, the kernel answers `422` with the errors by field.

When every field is `readonly`, the whole class can be `readonly`, and then `readonly` is not
written on each field:

```php
final readonly class RestockItemRequest
{
    public function __construct(
        #[Positive]
        public int $productId,

        #[Positive]
        public int $quantity
    ) {
    }
}
```

Both are fine; the kernel builds them the same way. In a `readonly` class every property must
be typed and `readonly`; static methods (as for `#[Assert]`) do not get in its way.

### A required field — without `#[Required]`

A field without `?` and without a default value is already required: when it is missing,
the answer is `422 is required`. `#[Required]` adds nothing there. It is needed only on a
field that may be empty (`?int`) or has a default value, yet must still be sent.

A default value only when it is real, like `$stock = 0`. When there is no real default,
none is set, so the client has to send the field.

### One request for create and update

`create` and `update` take the same `ProductRequest`: a `PUT` sends the whole object, the
same fields with the same rules.

### An action — its own small request

An action on an object is not an update. It gets its own request and its own route, with
the one or two fields it needs:

```php
final class RestockRequest
{
    public function __construct(
        #[Positive]
        public readonly int $quantity
    ) {
    }
}
```

```php
#[PostMapping('{id:\d+}/restock')]
public function restock(#[PathVariable] int $id, #[RequestJson, Valid] RestockRequest $request): ResponseEntity
{
    return ResponseEntity::ok(
        $this->service->restock($id, $request)
    );
}
```

### The filters of a list — a request from the query

When a list takes more than a couple of parameters, they are gathered into a class taken
with `#[RequestQuery, Valid]`. Every field is optional: pagination with default values,
filters `null` when not given.

```php
final class OrderListRequest
{
    public function __construct(
        #[Min(1)]
        public readonly int $page = 1,

        #[Min(1)]
        #[Max(100)]
        public readonly int $size = 20,

        public readonly ?OrderStatus $status = null,

        #[Positive]
        public readonly ?int $productId = null,

        #[Assert(PeriodRequest::class . '::ordered')]
        public readonly ?PeriodRequest $created = null
    ) {
    }
}
```

```php
#[GetMapping]
public function list(#[RequestQuery, Valid] OrderListRequest $request): ResponseEntity
{
    return ResponseEntity::ok(
        $this->service->list($request)
    );
}
```

- The kernel casts the types itself: enums (`?status=paid`), dates, numbers. A wrong value
  is a `422`.
- The kernel matches query names itself (since 4.8.4): `?productId=`, `?product_id=` and
  `?product-id=` all reach the same field.
- A nested object arrives as `?created[from]=2026-12-01&created[to]=2026-12-31`.

In the service a filter that was not given becomes `null`, and `Qb::and` skips `null`:

```php
->where(Qb::and(
    $request->status ? Qb::eq('o.status', $request->status->value) : null,
    $request->productId ? Qb::eq('o.product_id', $request->productId) : null,
    $request->created?->from ? Qb::gte('o.created_at', $request->created->from->format('Y-m-d H:i:s')) : null,
    $request->created?->to ? Qb::lte('o.created_at', $request->created->to->format('Y-m-d H:i:s')) : null
))
```

### A nested object

A field whose type is another request class is validated whole: its attributes run
**without `#[Valid]` on the field**. Its errors come with a path: `created.from`.

A check across the nested object's fields (`from` not after `to`) is an `#[Assert]` on the
field itself: the function receives the whole object.

```php
final class PeriodRequest
{
    public function __construct(
        public readonly ?DateTimeImmutable $from = null,
        public readonly ?DateTimeImmutable $to = null
    ) {
    }

    public static function ordered(mixed $period, string $field): ?string
    {
        return $period?->from && $period?->to && $period->from > $period->to
            ? 'from must not be after to'
            : null;
    }
}
```

### A list of objects — `#[ListOf]`

An array of objects is described with `#[ListOf(Element::class)]`, and the docblock says
`@param list<Element>`, so the IDE and the analyser know the element type:

```php
final class BulkRestockRequest
{
    /** @param list<RestockItemRequest> $items */
    public function __construct(
        #[ListOf(RestockItemRequest::class)]
        #[Size(1, 100)]
        #[Assert(self::class . '::distinctProducts')]
        public readonly array $items
    ) {
    }

    public static function distinctProducts(mixed $items, string $field): ?string
    {
        $ids = array_map(fn(RestockItemRequest $item) => $item->productId, $items);
        return count($ids) === count(array_unique($ids)) ? null : 'must not repeat a product';
    }
}
```

```php
final class RestockItemRequest
{
    public function __construct(
        #[Positive]
        public readonly int $productId,

        #[Positive]
        public readonly int $quantity
    ) {
    }
}
```

- Every element is always validated. Its errors come with an index: `items[1].quantity`.
- **The elements first, the list after** (since 4.8.5). While the elements have errors, the
  response names only them. `#[Size]` and `#[Assert]` on the list itself are checked after,
  over the whole list that was sent.
- `Size` on a list limits the number of elements: an empty list and one too long are cut off
  before the service.

### A check of your own — `#[Assert]`

The check is a `public static` method with the signature
`(mixed $value, string $field): ?string`. It returns the error text, or `null` when all is
well. It is referenced as `self::class . '::method'` (or `Other::class . '::method'`), not as
a string with the class name: that way the IDE and a rename find it.

The method lives in the request class it belongs to. When the check is about a nested
object, like `ordered`, it lives in that object's class.

### The border: the request checks the shape, the service checks the database

The request checks only what the data itself shows: type, presence, range, format, the
relation between fields, repeats in a list. Everything that needs the database is the
service's:

- whether the product exists — a `404` from the service
  (`$this->productService->get($request->productId)`);
- whether there is enough stock — a `ClientError` from the service;
- whether a name is unique — the service as well.

A request never goes to the database: a validation attribute knows nothing of repositories.

For example, in a bulk restock the request cuts off an empty list and repeated products, and
the service finds each product within one transaction. An unknown product is a `404`, and
no stock changes.

```php
/**
 * @return list<Product>
 * @throws NotFoundException
 */
public function bulkRestock(BulkRestockRequest $request): array
{
    // All or none: an unknown product leaves every stock as it was.
    $this->repo->db()->transaction(function () use ($request) {
        foreach ($request->items as $item) {
            $model = $this->get($item->productId);
            $this->repo->update(['stock' => $model->stock + $item->quantity], Qb::eq('id', $model->id));
        }
    });
    return array_map(
        fn($item) => $this->get($item->productId),
        $request->items
    );
}
```

## Responses

Two ways:

- **`JsonSerializable` on the entity** — the same entity, drawn differently;
- **a class in `Dto/`** — a different set of data: a custom `select`, several sources,
  data from outside, something that depends on who is asking.

### A view of the entity — `JsonSerializable`

When the entity itself goes out, but in another shape — `jsonSerialize()` on it. Like
Jackson's annotations on an entity in Spring (`@JsonProperty`, `@JsonIgnore`,
`@JsonGetter`).

```php
#[Table]
class Product implements JsonSerializable
{
    // … the columns, in snake_case

    public function jsonSerialize(): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'price' => $this->price,
            'round' => [
                'step' => $this->round_step,
                'value' => $this->round_value
            ],
            'createdAt' => $this->created_at ? new DateTimeImmutable($this->created_at)->format(DATE_ATOM) : null
        ];
    }
}
```

**What it does — only from its own fields:** rename to camelCase, group (`round_step`,
`round_value` → `round: {step, value}`), format, compute from what the object already
holds, leave out what is internal.

- **Every key in camelCase**, no mix: if the entity has `jsonSerialize()`, not a single
  snake_case key leaves it.
- **It is an allow-list:** a new column does not go out until it is added here.
- It works wherever the entity is encoded to JSON: a single record, a list,
  `Wrapper::paginator`. The cache (`#[Cacheable]`) stores the object with `serialize()` —
  `jsonSerialize()` does not touch it.

**What it does not do:**

- **It does not pull data from outside** (a url from the cache by id, a related record):
  `json_encode` looks like formatting but goes to a store — a list of a hundred rows makes
  a hundred calls nobody sees. An entity is not injected, so it would have to call things
  statically. Such data is a `Dto`, or is fetched in the service with one query for the
  whole list. Sometimes the developer does it otherwise on purpose — that is their call;
  the assistant does not write it that way by itself.
- **It does not decide what to show to this user:** the entity knows nothing of the
  request. That is a `Dto`.

### A set of data — a class in `Dto/`

When what goes out is not one entity but a set of its own — a custom `select`, a `join`,
something assembled from several sources — it gets a class in `Dto/`. Such a class is not
only for responses: the same object may go to an export, a thread, another service.

**Named by its content, no suffix:** `OrderListItem`, `OrderDetail`, `ProductStock`. Not
`…Data` (says nothing) and not `…View` if the object is used for more than showing. A
folder of its own (`Dto/Orders/`) when one area has more than two such classes. Properties
in camelCase: a `Dto` is on this side of the border, as a `Request` is.

**How it is filled depends on the source.**

Filled by a query: `findAll(X::class)` / `find(X::class)`. ppa creates the object with
`PDO::FETCH_CLASS`: it writes the columns into the properties first, then calls the
constructor **with no arguments**. So — public properties, no constructor; the names are
set by aliases in SQL (in Postgres, quoted — otherwise `productId` becomes `productid`):

```php
final class OrderListItem
{
    public int $id;
    public int $productId;
    public string $productName;
    public int $quantity;
    public string $status;
    public string $createdAt {
        set => new DateTimeImmutable($value)->format(DATE_ATOM);
    }
}
```

The hook on `createdAt` turns the database's date into ISO 8601 (see
[Dates](#dates--iso-8601)).

```php
/** @return WrapResult<OrderListItem> */
public function list(int $page, int $size): WrapResult
{
    return Wrapper::paginator(
        $this->repo
            ->select('o.id, o.product_id AS "productId", p.name AS "productName",'
                . ' o.quantity, o.status, o.created_at AS "createdAt"')
            ->as('o')
            ->join(ProductRepository::instance('p'), 'p.id = o.product_id')
            ->orderBy('o.id DESC'),
        limit: $size,
        page: $page,
        entityClassName: OrderListItem::class
    );
}
```

Assembled by code: `readonly`, a constructor and a named factory `from(…)`. Several
sources — a factory for each (`fromEntity(…)`, `fromRow(array $row)`), not
`Order|array $data` in the constructor:

```php
final readonly class OrderDetail
{
    public function __construct(
        public int $id,
        public int $quantity,
        public string $status,
        public Product $product
    ) {
    }

    public static function from(Order $order, Product $product): self
    {
        return new self(
            $order->id,
            $order->quantity,
            $order->status,
            $product
        );
    }
}
```

```php
/** @throws NotFoundException */
public function detail(int $id): OrderDetail
{
    $order = $this->get($id);
    return OrderDetail::from(
        $order,
        $this->productService->get($order->product_id)
    );
}
```

The two ways combine: `OrderDetail` holds the `Product` entity, and the product is drawn by
its own `jsonSerialize()`.

### Response codes

| Action | Response | Body |
| --- | --- | --- |
| `GET` a list | `ok()` — 200 | `{meta, data}` |
| `GET` one record | `ok()` — 200 | the object |
| `POST` create | `created()` — 201 | the created object |
| `PUT` update | `ok()` — 200 | the object after the update |
| `POST {id}/restock`, `/done` (an action) | `ok()` — 200 | the object after the action |
| `DELETE` | `noContent()` — 204 | empty |
| Work put on a queue | `accepted()` — 202 | what was queued, if needed |

After a create, an update or an action the client gets the whole object as it now is in
the database: no second request to read it again. So after writing, the service returns the
record read anew (`return $this->get($id);`): it already holds what the database filled
in — `id`, `created_at`, the defaults.

```
POST /orders {"productId":1,"quantity":1}
[201] {"id":3,"productId":1,"quantity":1,"status":"new","createdAt":"2026-12-20T21:59:02+00:00"}
```

No `Location` header on a `201`: the created object is already in the body.

### Errors in the response

The controller does not build errors: the service throws them, the kernel builds the
response (see [Errors](#errors)). The body is the same for all — `code` and `message`; the
`debug` and `exception` fields are added only with `DEBUG=true`.

| What happened | Where from | Code |
| --- | --- | --- |
| The request failed validation | the kernel, by itself | `422`, with `errors` by field |
| No such record | the service, `NotFoundException` | `404` |
| A rule is not met (not enough stock, the name is taken) | the service, `ClientError` | `409` by default |

```
GET /products/999
[404] {"code":404,"message":"Product 999 not found"}
```

```
POST /orders {"productId":0}
[422] {"code":422,"message":"Validation failed","errors":{
        "productId":["must be positive"],
        "quantity":["is required"]}}
```

### Lists and pagination

A list that can grow goes out page by page through `Wrapper::paginator`. The response is
`{meta, data}`:

```
GET /orders?size=1
[200] {"meta":{"current":1,"size":1,"total":3,"pages":3,"previous":null,"next":2},
       "data":[{"id":3,"productId":1,"productName":"Lab mug","quantity":1,"status":"new",
                "createdAt":"2026-12-20T21:59:02+00:00"}]}
```

- `page` and `size` come in the request with default values (`1` and `20`) and a ceiling:
  `#[Max(100)]` on `size` (see
  [The filters of a list](#the-filters-of-a-list--a-request-from-the-query)).
- The order is set by the service (`orderBy('o.id DESC')`), not by the client, unless the
  task asks otherwise.
- The element type goes in the docblock: `@return WrapResult<OrderListItem>`.

Without pagination — as a plain array — goes what will not grow: a short reference list,
a list of statuses, the result of a bulk action (`bulkRestock()` returns `list<Product>`).

### Dates — ISO 8601

A date goes out in ISO 8601: `"2026-12-09T20:11:45+00:00"`, not as the database's string
(Postgres gives `"2026-12-09 20:11:45.460476+00"`). In the entity the date stays the
database's string — the entity writes it back on `update`; the format changes only on the
way out.

In the entity's `jsonSerialize()`:

```php
'createdAt' => $this->created_at ? new DateTimeImmutable($this->created_at)->format(DATE_ATOM) : null,
```

In a `Dto` assembled by code — in the factory:

```php
public static function from(Order $order, Product $product): self
{
    return new self(
        $order->id,
        $order->quantity,
        $order->status,
        new DateTimeImmutable($order->created_at)->format(DATE_ATOM),
        $product
    );
}
```

In a `Dto` filled by a query (`FETCH_CLASS`) — with a property hook (PHP 8.4): PDO writes
the value through it, and the object already holds the ISO string.

```php
final class OrderListItem
{
    public int $id;
    public int $productId;
    public string $productName;
    public int $quantity;
    public string $status;
    public string $createdAt {
        set => new DateTimeImmutable($value)->format(DATE_ATOM);
    }
}
```

## Entities and repositories

### A whole entity

```php
#[Table]
class Order implements JsonSerializable
{
    #[BigId]
    public ?int $id = null;

    #[BigInteger]
    #[ForeignRepo(ProductRepository::class)]
    public int $product_id;

    #[Integer]
    public int $quantity;

    #[Varchar(16)]
    #[CheckEnum(OrderStatus::class)]
    public string $status = OrderStatus::New->value;

    #[Timestamp]
    #[DefaultVal('CURRENT_TIMESTAMP')]
    public ?string $created_at = null;

    public function jsonSerialize(): array
    {
        // … see Responses
    }
}
```

**The order of the properties:** `id` first, then the entity's own columns, the service
dates (`created_at`, `updated_at`) last. After the properties — the methods:
`jsonSerialize()`.

**`id`** — `#[BigId] public ?int $id = null;`. `null`, because the database hands out the
number: `insert()` skips the properties that are `null`.

**A default value goes on the property itself:** `= 0`, `= OrderStatus::New->value`. ppa
carries it into the schema as `DEFAULT`. `#[DefaultVal]` is only for a database expression
that cannot be written in PHP: `#[DefaultVal('CURRENT_TIMESTAMP')]`.

**A date the database sets** — `?string`, `null`: the database fills it on insert. In the
entity the date stays the database's string; it goes out in ISO 8601 (see
[Dates](#dates--iso-8601)).

### A default value only when it is real

**A field the code must fill is declared with no value:** `public int $product_id;`, not
`= 0`. ppa carries a property's default into the schema as `DEFAULT`. A fake zero or empty
string becomes `DEFAULT 0` / `DEFAULT ''`, and a forgotten field is silently written as
zero. With no value the column comes out `NOT NULL` with no `DEFAULT`: forget to fill it —
the database refuses the insert.

A default is set only when it is real, when a new record really has it: the status `new`,
a stock of `0`.

```php
#[BigInteger]
#[ForeignRepo(ProductRepository::class)]
public int $product_id;                              // ✓ the code must set it

#[Integer]
public int $quantity;                                // ✓

#[Varchar(16)]
#[CheckEnum(OrderStatus::class)]
public string $status = OrderStatus::New->value;     // ✓ a new order is new
```

```php
public int $product_id = 0;                          // ✗ DEFAULT 0: a forgotten one goes in as 0
public string $name = '';                            // ✗
```

### A foreign key — with `#[ForeignRepo]`

**A foreign key is set with `#[ForeignRepo]` and the repository's class:**

```php
#[BigInteger]
#[ForeignRepo(ProductRepository::class)]
public int $product_id;
```

Why not `#[ForeignKey('products', 'id')]`:

- **a reference to a class, not a string** — a typo shows at once, the IDE jumps to the
  repository;
- **the exact name** — the repository itself names the table with its schema
  (`test.products`) and the primary key column (`mapIdentifierColumnName()`);
- **a rename carries over** — change `$table` in the repository, the key picks it up.

`#[ForeignKey]` is for when the target table has no repository in the project: another
service owns the table, or the key points at another schema on purpose.

### An enum in a column — as a string

A column holding enum values is a `#[Varchar]` with `#[CheckEnum]`, and the property holds
the string: `->value`, not the enum itself. ppa writes and reads a string, and `CheckEnum`
keeps the database from taking a value outside the enum.

```php
#[Varchar(16)]
#[CheckEnum(OrderStatus::class)]
public string $status = OrderStatus::New->value;
```

```php
$model->status = OrderStatus::Done->value;                    // writing
if ($model->status === OrderStatus::New->value) { /* … */ }   // comparing
```

The enum itself (`OrderStatus`) lives in `Dto/`, with the other helper types.

### Money — `Decimal` and a string

```php
#[Decimal(12, 2)]
public string $price;
```

Not `float`: in `float`, `0.1 + 0.2` is not `0.3`. An amount is stored and passed as a
string (`"4.50"`), and computed with `BcMath\Number` or `Decimal` when arithmetic is needed.

### The repository

```php
#[Singleton]
/** @extends Repository<Order> */
class OrderRepository extends Repository
{
    public static string $table = 'orders';
    protected string $entityClassName = Order::class;
    protected string $dbConfigClassName = MainDbConfig::class;
}
```

- **`#[Singleton]`** — as the `make` template has it. Without it the container builds a
  new instance for every injection (the default is `Transient`). One instance per process
  is safe: ppa keeps the state of a query (`select`, `where`, `join`) not in the
  repository's properties but in the current coroutine's context, so concurrent requests
  do not get in each other's way.
- **`@extends Repository<Order>`** — so that for the IDE and the analyser `find()` and
  `findAll()` return `Order`.
- **The table in the plural, the entity in the singular:** `orders` and `Order`.
- **A repository has no properties of its own holding query data.** A method keeps its
  state in local variables and in the query chain — otherwise one instance per process
  stops being safe.
- `ProductRepository::instance('p')` for a `join` stays: it is a separate object with its
  own alias on purpose, and the container has nothing to do with it.

### Where a query lives

**A simple query — in the service**, through `$this->repo`: it reads next to what it is
for.

```php
$this->repo->update(['stock' => $model->stock + $request->quantity], Qb::eq('id', $id));
```

**A frequent or complex one — a method of the repository:** when the same query is needed
in several places, or it is so long it hides the service's logic. The method is named by
what it means and returns a finished result:

```php
#[Singleton]
/** @extends Repository<Product> */
class ProductRepository extends Repository
{
    public static string $table = 'products';
    protected string $entityClassName = Product::class;
    protected string $dbConfigClassName = MainDbConfig::class;

    /** @return list<Product> */
    public function lowStock(int $below): array
    {
        return $this
            ->where(Qb::lt('stock', $below))
            ->orderBy('stock')
            ->findAll();
    }
}
```

```php
$products = $this->repo->lowStock(5);
```

### Changing an entity and the schema

How to add, rename or drop a column, and how that reaches the database (schema versions in
`ppa/<Config>/V00x_*.json`, snapshot, migrate) — a guide of its own.
<!-- TODO: link the guide on changing entities once it is written. -->

## Services

### The service class

```php
#[Singleton]
final class OrderService
{
    #[Autowired]
    private OrderRepository $repo;

    #[Autowired]
    private ProductService $productService;

    // …
}
```

- **`#[Singleton]`**, as on a repository. A controller is made anew for every request, and
  without the attribute its services would be built anew with it every time (the DI default
  is `Transient`). One instance per process is safe as long as the service's properties hold
  only injected dependencies.
- **A service has no properties of its own holding request data:** no current user, no
  intermediate results. Under Swoole one instance serves parallel requests, and such a
  property would mix them up. Request data is passed as parameters.
- **A service does not know about HTTP.** It takes a request (`…Request`) or plain values
  and returns an entity, a `Dto` or a `WrapResult`. `ResponseEntity` and response codes are
  the controller's business; the service only throws exceptions (see [Errors](#errors)).

### Reading, creating, updating

**`find()` and `get()`**, as `findById` / `getById` in Spring Data:

```php
public function find(int $id): ?Product
{
    return $this->repo->findById($id);
}

/** @throws NotFoundException */
public function get(int $id): Product
{
    return $this->find($id) ?? throw new NotFoundException("Product {$id} not found");
}
```

- `get()` — when the object must be there: a controller, `update`, `delete`.
- `find()` — when "not there" is an ordinary answer: a command, a process, an "is there"
  check.

**Create through the entity**, not an array: the IDE checks the properties, the columns are
described in one place — the entity:

```php
public function create(ProductRequest $request): Product
{
    $model = new Product();
    $model->name = $request->name;
    $model->price = $request->price;
    $model->stock = $request->stock;
    $model->id = $this->repo->insert($model);
    return $this->get((int) $model->id);
}
```

- Properties that are `null` (`id`, `created_at`) `insert()` skips — the database fills
  them.
- `get()` at the end re-reads the record and returns what the database filled in
  (`created_at`, defaults).

**Update — depends on how much of the record changes.** Either way `get($id)` comes first:
no record — `404`; the rules are checked here too ("a closed order cannot be closed").

The record is edited **as a whole** — an edit form, `PUT` — through the model:

```php
public function update(int $id, ProductRequest $request): Product
{
    $model = $this->get($id);
    $model->name = $request->name;
    $model->price = $request->price;
    $model->stock = $request->stock;
    $this->repo->update($model, Qb::eq('id', $id));
    return $this->get($id);
}
```

**An action changes one or two columns** — a status, a flag, a counter, a time — with an
array of just those columns:

```php
public function close(int $id): Order
{
    $model = $this->get($id);
    // the rules of closing: $model->status, …
    $this->repo->update(
        [
            'status' => OrderStatus::Closed->value,
            'last_update' => TimeTool::now()->format('Y-m-d H:i:s')
        ],
        Qb::eq('id', $id)
    );
    return $this->get($id);
}
```

Why not the model here too: `update()` with a model writes **all** its properties. If
another request changed another column meanwhile, the model writes the old value over it
and wipes out that change. An array writes only what really changes.

### Another service — through the service

When a service needs another one's data or action, it calls the other service, not its
repository. `OrderService` checks the product through `ProductService::get()` and takes the
stock through `ProductService::takeStock()`:

```php
public function create(OrderRequest $request): Order
{
    $this->productService->get($request->productId);   // 404 if there is no such product

    $model = new Order();
    $model->product_id = $request->productId;
    // …
}
```

This way the `404` text and the rule "is there enough stock" live in one place — in
`ProductService`. Another one's repository is taken only for a query:
`ProductRepository::instance('p')` in a `join`.

**Dependencies go one way.** `OrderService` depends on `ProductService`, there is no
dependency back. If two services need each other, the common part moves into a third one.

### A rule — a method with a clear name

A rule is checked by a private method named after the rule, which throws `ClientError`:

```php
/** @throws ClientError */
private function mustBeNew(Order $model): void
{
    if ($model->status !== OrderStatus::New->value) {
        throw new ClientError("Order {$model->id} is {$model->status}, not new");
    }
}
```

An action method then reads as a list of steps: `$this->get($id)`, `$this->mustBeNew($model)`,
then the action itself.

### A transaction

When several writes must go through together or not at all —
`$this->repo->db()->transaction()`:

```php
/** @throws NotFoundException|ClientError */
public function done(int $id): Order
{
    $model = $this->get($id);
    $this->mustBeNew($model);

    // Both or neither: the stock taken and the order done.
    $this->repo->db()->transaction(function () use ($model) {
        $this->productService->takeStock($model->product_id, $model->quantity);
        $this->repo->update(['status' => OrderStatus::Done->value], Qb::eq('id', $model->id));
    });
    return $this->get($id);
}
```

- **The scenario method opens it** — the one that decides "all or nothing" (`done()`). The
  methods it calls (`takeStock()`) do not open their own: there are no nested transactions,
  and `beginTransaction()` inside an open one fails with a PDO error.
- **The transaction covers other repositories too.** Within one request all repositories
  with the same database config work through one connection, so `takeStock()` through
  `ProductRepository` falls into the same transaction. Another config is another database and
  another transaction.
- **An exception inside — a rollback**, and the exception goes on. The kernel builds the
  response, as usual.
- **Checks before the transaction, reading the result after it:** `get()` and `mustBeNew()`
  before, `return $this->get($id)` after. Inside — only what must go through together.
- **Nothing long goes inside:** HTTP calls, waiting, emails. An open transaction holds the
  connection and the locks.

Reading and writing in one transaction do not protect from a parallel request:
`takeStock()` reads the stock and writes `stock - quantity`, and two `done()` at the same
time can both read `10`. Where it matters, the developer chooses the protection — an atomic
`UPDATE … SET stock = stock - ? WHERE stock >= ?`, or `SELECT … FOR UPDATE` inside the
transaction.

## Errors

**The service throws, the kernel builds the response.** A service does not pass `null` or
`false` up for the controller to decide what to answer: it throws an exception, and the
kernel turns it into a response with a code and one shape of body:

```
GET /products/999   →   404 {"code":404,"message":"Product 999 not found"}
```

An exception flies through any chain of calls (service → service → service) — the check
does not have to be carried up by hand.

**"Not found" is an exception of its own** in `Exceptions/`: the `404` is set in one
place, and the service writes by meaning, with no HTTP codes:

```php
final class NotFoundException extends ClientError
{
    protected $code = 404;
}
```

```php
throw new NotFoundException("Product {$id} not found");
```

A broken domain rule is a `ClientError` (`409` by default, logged as a `warning`); another
code goes as the second argument:
`ClientError::throw('Slot is booked', HttpCode::UNPROCESSABLE_ENTITY)`.

## Configuration and wiring

### Dependencies — with `#[Autowired]`

A class's dependencies — services, repositories — are injected with `#[Autowired]`. That is
the default way, as in Spring:

```php
#[Autowired]
private ProductRepository $repo;

public function find(int $id): ?Product
{
    return $this->repo->findById($id);
}
```

**How the property is named:**

| Where | The main dependency | Others |
| --- | --- | --- |
| controller → service | `$service` — the controller's main service | `$orderService`, `$clientService` |
| service → repository | `$repo` — the service's main repository | `$orderRepo`, `$clientRepo` |

"Main" is the one the class exists for: for `ProductController` it is `ProductService`, for
`ProductService` — `ProductRepository`. The others are named after their class in
camelCase; `Repository` in the name is shortened to `Repo`.

**A repository is injected too,** not created with `ProductRepository::instance()` in each
method. That is safe in a singleton service as well: under Swoole the repository keeps the
query being built separately for each coroutine, and resets it once the query runs. One
condition: the query is built and run **in one expression**, with no code between `where()`
and `findAll()` — otherwise conditions left behind by an exception go into the next query.

`::instance()` — when one expression needs a **second, independent** query of the same
repository (a subquery, `join`, `with`), or outside the container.

### The database and Redis config

**By default a config is simple:** the class extends the driver's config and fills
`setUp()`. The connection pool works as it is, with its own values.

```php
#[Migratable]
final class MainDbConfig extends PgDbConfig
{
    public function setUp(): void
    {
        $this->host = env('DB_HOST', 'localhost');
        // …
    }
}
```

**Extend it when it is needed.** The options exist, but nothing breaks without them, so
they are not added in advance:

| Needed | What to add | Without it |
| --- | --- | --- |
| Tune the pool: size, wait, keepalive, idle | `implements PpaPoolConfigInterface` + `use PpaPoolTrait;` and the properties you need | a pool of 5 connections, a 3 s wait |
| A query through the config itself, with no repository: `MainDbConfig::instance()`, `MainDbConfig::cte()` | `use PpaCallTrait;` | no such methods — `Call to undefined method` |
| Tune the Redis pool | `implements RedisPoolConfigInterface` + `use RedisPoolTrait;` and the properties | a pool of 10 connections, a 3 s wait |

The pool properties: `$poolMaxConnections`, `$poolWaitTimeout`, `$keepaliveTime`,
`$idleTimeout`, `$minimumIdle`. Without the interface they are not read, even when
declared.

```php
#[Migratable]
final class MainDbConfig extends PgDbConfig implements PpaPoolConfigInterface
{
    use PpaCallTrait;
    use PpaPoolTrait;

    public int $poolMaxConnections = 20;

    public function setUp(): void
    {
        // …
    }
}
```

Redis already has `instance()`: `RedisConfig` brings it in by itself.

## Style

Formatting — attributes, wrapping, comments — is the same for every class: `code-style.md`.

# Conventions: how the code is written

How code is written in a Winter project: names, the shape of each kind of class, how
everything is wired together. Where a class goes — `architecture.md`; what already exists —
`knowledge-base.md`; how code is formatted — `code-style.md`.

**These are the author's usual patterns, not the only right way.** Where the project already
does it differently, follow the project. The examples show the shape, they do not cover every
case: load, locking, edge cases — the developer and the assistant decide them for the task at
hand. Each pattern comes with its reason: knowing the reason, you can see when it does not
fit.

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
        #[RequestParam, Min(1), Max(100)] int $size = 20,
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
        public readonly int $stock = 0,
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
        public int $quantity,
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
        public readonly int $quantity,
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
        public readonly ?PeriodRequest $created = null,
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
    $request->created?->to ? Qb::lte('o.created_at', $request->created->to->format('Y-m-d H:i:s')) : null,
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
        public readonly ?DateTimeImmutable $to = null,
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
        public readonly array $items,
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
        public readonly int $quantity,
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
        $request->items,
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
                'value' => $this->round_value,
            ],
            'createdAt' => $this->created_at,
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
}
```

```php
/** @return WrapResult<OrderListItem> */
public function list(int $page, int $size): WrapResult
{
    return Wrapper::paginator(
        $this->repo
            ->select('o.id, o.product_id AS "productId", p.name AS "productName", o.quantity, o.status')
            ->as('o')
            ->join(ProductRepository::instance('p'), 'p.id = o.product_id')
            ->orderBy('o.id DESC'),
        limit: $size,
        page: $page,
        entityClassName: OrderListItem::class,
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
        public Product $product,
    ) {
    }

    public static function from(Order $order, Product $product): self
    {
        return new self(
            $order->id,
            $order->quantity,
            $order->status,
            $product,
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
        $this->productService->get($order->product_id),
    );
}
```

The two ways combine: `OrderDetail` holds the `Product` entity, and the product is drawn by
its own `jsonSerialize()`.

## Entities and repositories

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

## Services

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
    $this->repo->update([
        'status' => OrderStatus::Closed->value,
        'last_update' => TimeTool::now()->format('Y-m-d H:i:s'),
    ], Qb::eq('id', $id));
    return $this->get($id);
}
```

Why not the model here too: `update()` with a model writes **all** its properties. If
another request changed another column meanwhile, the model writes the old value over it
and wipes out that change. An array writes only what really changes.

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

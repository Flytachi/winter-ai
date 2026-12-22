# Queries to the database

How the author writes queries with the ppa query builder, from a simple filter to a heavy
report. Where a query lives — in the repository or in the service — is in
`base/conventions.md`, "Where a query lives". This guide is about how a query is built.

The builder covers almost everything a query needs: `join`, `groupBy`, `having`,
subqueries, `union`, `with` (CTE), window functions in `select`. Raw SQL through
`rawFetch()` is for a query the builder cannot build at all, not for a query that is long.

## Values — only as parameters

A value gets into a query through `Qb` (`Qb::eq`, `Qb::gte`, `Qb::in`…) or, when its place
is in `select()` or `having()`, through `binding()` with a `CDOBind`. A value is never glued
into the SQL string, not even one that is "surely a number".

```php
return $this->orderRepo
    ->select('p.id AS "productId", SUM(o.quantity) AS "soldQuantity"')
    ->as('o')
    ->join(ProductRepository::instance('p'), 'p.id = o.product_id')
    ->where(Qb::eq('o.status', OrderStatus::Done->value))
    ->groupBy('p.id')
    ->having('SUM(o.quantity) >= :minQuantity')
    ->binding([new CDOBind('minQuantity', $request->minQuantity)])
    ->findAll(TopSeller::class);
```

## Optional filters — `null` inside `Qb::and`

`Qb::and` skips `null`. A filter the request did not give is written as `null`, and the
condition is not put together piece by piece with `if`.

```php
->where(Qb::and(
    Qb::eq('o.status', OrderStatus::Done->value),
    $from ? Qb::gte('o.created_at', $from->format('Y-m-d H:i:s')) : null,
    $to ? Qb::lte('o.created_at', $to->format('Y-m-d H:i:s')) : null,
))
```

## The result — into a class from `Dto/`

When a query returns a set of fields rather than an entity, the fields are described by a
class in `Dto/`, and the class is passed to `findAll(X::class)`. The names in `select` are
in double quotes and in camelCase (`AS "soldQuantity"`): without the quotes PostgreSQL turns
them to lower case.

A sum of money comes as a string (`"13.20"`), as a `DECIMAL` column does. When the sum can
be empty, `COALESCE` gets a zero of the same type — otherwise an empty sum comes as `"0"`,
not `"0.00"`:

```php
'COALESCE(SUM(o.quantity * p.price), CAST(0 AS DECIMAL(12, 2))) AS "revenue"'
```

## A subquery and a CTE — on an object of their own

The injected repository is a singleton, and it is busy with the outer query. A subquery, a
CTE or a joined query is built on a separate object: `OrderRepository::instance('o')`.

```php
$orders = OrderRepository::instance('o')
    ->select('1')
    ->where(Qb::raw('o.product_id = p.id'))
    ->buildSql();

return $this->productRepo
    ->as('p')
    ->where(Qb::raw("NOT EXISTS ({$orders})"))
    ->findAll();
```

## A heavy report — every table is read once

A report over many rows (products, warehouses, clients) from several sources is built this
way: each source is one CTE that goes over its table once, grouped by the key, and the main
table joins all of them with `LEFT JOIN`. A row with no data in a source gets a zero through
`COALESCE`.

A subquery per row in `select` — `(SELECT SUM(…) FROM orders WHERE product_id = p.id)` —
runs as many times as the report has rows. On large tables it is the difference between
seconds and minutes: in one of the author's projects a warehouse report on MariaDB took
~95 s with such subqueries and ~1 s after it was rewritten to one pass over each table.

```php
// One pass over the orders per source, grouped by product.
$sold = OrderRepository::instance()
    ->select('product_id, COUNT(*) AS orders, SUM(quantity) AS quantity')
    ->where($inPeriod(OrderStatus::Done->value))
    ->groupBy('product_id');

$reserved = OrderRepository::instance()
    ->select('product_id, SUM(quantity) AS quantity')
    ->where(Qb::eq('status', OrderStatus::New->value))
    ->groupBy('product_id');

return $this->productRepo
    ->with('sold', $sold)
    ->with('reserved', $reserved)
    ->select(implode(', ', [
        'p.id AS "productId"',
        'COALESCE(s.quantity, 0) AS "soldQuantity"',
        'COALESCE(r.quantity, 0) AS "reservedQuantity"',
        'p.stock - COALESCE(r.quantity, 0) AS "available"',
        'RANK() OVER (ORDER BY COALESCE(s.quantity, 0) DESC) AS "rank"',
    ]))
    ->as('p')
    ->joinLeft('sold s', 's.product_id = p.id')
    ->joinLeft('reserved r', 'r.product_id = p.id')
    ->findAll(ProductMovement::class);
```

A long `select` is easier to read when it is built from an array with `implode`, one field
per line. A repeated condition (a period) is a closure that returns a `Qb`: the parameter
names of `Qb` are unique, so one condition can go into several CTEs.

## A source without a table — `cte()`

A database config has `MainDbConfig::cte()`: the query builder with no entity and no table
of its own. The source is given in `from()`: a CTE from `with()`, `generate_series`,
`VALUES`, or a table by its name. Every call to `cte()` is a new object, so subqueries can be
built right on it. The result is `stdClass`, or the class passed to `findAll(X::class)`.

An example is a calendar: every day of a period, with zeros on the days without sales. The
days are not stored anywhere — the database generates them; the orders still come through
their repository.

```php
// Every day from $from to $to, one row each.
$days = MainDbConfig::cte()
    ->select("generate_series(CAST(:from AS date), CAST(:to AS date), interval '1 day')::date AS day")
    ->binding([
        new CDOBind('from', $from->format('Y-m-d')),
        new CDOBind('to', $to->format('Y-m-d')),
    ]);

$sales = OrderRepository::instance()
    ->select('created_at::date AS day, COUNT(*) AS orders, SUM(quantity) AS quantity')
    ->where(Qb::eq('status', OrderStatus::Done->value))
    ->groupBy('1');

return MainDbConfig::cte()
    ->with('days', $days)
    ->with('sales', $sales)
    ->select('d.day AS "day", COALESCE(s.orders, 0) AS "ordersCount"')
    ->from('days d')
    ->joinLeft('sales s', 's.day = d.day')
    ->orderBy('d.day')
    ->findAll(DailySales::class);
```

Which one to take:

- **a quick test or a one-off query** — `cte()` with a table by its name
  (`->from('test.orders')`), no entity, no repository;
- **a source without a table** (`generate_series`, `VALUES`, a CTE) — `cte()`;
- **a query that stays in the code, to a table with an entity** — its repository: it puts in
  the table with its schema, and the query does not break when the table is renamed.

## A query for one database — say so

When a query uses what other databases do not have (`date_trunc`, `::date`,
`generate_series` in PostgreSQL; `IF`, `DATE()` in MariaDB), the comment above the method
says so, in one line: `PostgreSQL: generate_series.`

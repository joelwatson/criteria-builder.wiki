Using CriteriaBuilder, you can limit the size of the result set via the DSL:

<pre>cb.limit({max}, {offset});

cb.limit(10, 5);
</pre>

## Example

<pre>var cb = new CriteriaBuilder.Builder({
    store: mystore
});
// select 10 rows, starting at 5
cb.limit(10, 5);
// run
cb.query();
</pre>
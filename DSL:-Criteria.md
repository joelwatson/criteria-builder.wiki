You can specify a number custom criteria to apply to the query that will be executed via the DSL:

<pre>cb.eq('orderNumber', '1234535');
</pre>

NOTE: [See here](#criteria) for the complete list of criteria.

NOTE: Each criteria convenience method has its own arguments. Please review to ensure the proper syntax.

## Multiple Criteria

To add multiple criteria, simply chain methods together:

<pre>cb.eq('orderNumber', '1234535')
  .between('orderDate', '2011-05-01', '2011-06-01');
</pre>

## Association Criteria

If you want to add criteria based on association fields, you will need to [add a join](#dsl-join) and use the join alias within the criteria:

<pre>cb.eq('orderNumber', '1234535')
  .like('u.lastName', 'McD%');
</pre>

## Custom Criteria

In addition to the criteria supported out of the box, it's also possible to define your own criteria by registering a custom function with CriteriaBuilder:

<pre>qb.customCriteria('myCustomCriteria', function(data) {
    return data['a.state'] != 'Iowa';
});
</pre>

The custom function will return a single argument which is a map of the current row's data, keyed by join aliases/field names:

<pre>// data 
{
    a.address: "100 West Ontario",
    _this.orderNumber: 123234324,
    u.firstName: "Johnny",
    ...
}
</pre>

## Example

<pre>var cb = new CriteriaBuilder.Builder({
    store: mystore
});
// add columns
cb.columns([['orderNumber'],['u.firstName', 'first']]);
// add joins
cb.join('user', 'u').join('address', 'a', 'user');
// register custom function
cb.customCriteria('myCustomCriteria', function(data) {
    return data['a.state'] != 'Iowa';
});
// run
cb.query({sql:sql});
</pre>
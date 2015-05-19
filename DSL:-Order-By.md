CriteriaBuilder allows you to influence the order of store/collection results via the DSL:

<pre>cb.order({propertyName}, {direction [ASC/DESC]});

cb.order('orderNumber', 'ASC');
</pre>

## Multiple Order By

Multiple sorters can be added by simply adding an additional order via the DSL:

<pre>cb.order('orderNumber', 'ASC');
cb.order('u.lastName', 'DESC');
// or just chain them!
cb.order('orderNumber', 'ASC')
  .order('u.lastName', 'DESC');
</pre>

**NOTE:** As with joins and criteria, sorting on association fields will require the inclusion of the join alias in the property name (see above).

## Example

<pre>var cb = new CriteriaBuilder.Builder({
    store: mystore
});
// add columns
cb.columns([['orderNumber'],['u.firstName', 'first']]);
// add join
cb.join('user', 'u');
// add order
cb.order('orderNumber', 'ASC')
  .order('u.lastName', 'DESC');
// run
cb.query({type:'collection'});
</pre>
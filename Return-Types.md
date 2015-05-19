CriteriaBuilder allows you to return data in 3 different ways:

*   Collection
*   Store
*   Filter

## Specifying a Return Type

You can specify a return type by setting "type" in the options object passed to the query method of CriteriaBuilder:

<pre>var cb = new CriteriaBuilder.Builder({
    store: mystore
});
// dsl or sql-like criteria
...
// run
cb.query({
    type:'collection'
});
</pre>

## Collection Type

When return type of "collection" is specified, **query()** will return an Ext.util.MixedCollection containing a result set which matches any criteria that was specified. The result set will additionally be sorted and limited based on prior configuration, and will contain only fields specified, fully aliased.

## Store Type

When return type of "store" is specified, **query()** will return an new Ext.data.Store containing a result set which matches any criteria that was specified. The result set will additionally be sorted and limited based on prior configuration, and will contain only fields specified, fully aliased.

If fields in the original models have data types defined, the fields in the new store instance will inherit those as well. The one exception is in the case of one-to-many associations, where the data from the "many" side will be an array ("auto" data type).

## Filter Type

This is a not a "return" type so much as it is a filter for the store. Basically, the result set created by the CriteriaBuilder query() will be used to filter the original store. However, the "filter" type does still return an array of model instances from the store that match the CriteriaBuilder result set.
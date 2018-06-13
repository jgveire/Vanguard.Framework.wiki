The CRUD controller makes it easy to retrieve data. It also support a wide variaty of options to filter the data. The filter are supplied via the query string. Below you can find all options supported by the CRUD controller.

* Filter
* Order By
* Page
* Page Size
* Select
* Sort Order

> Note that property names are case insensitive for all options; both LicensePlate and licenseplate are valid property names.

## Filter
With the filter option it is possible to filter the return items. Currently only the equal expression is supported.

```
// Integer example
https://example.com/api/v1/cars?filter=id eq 2465
```

```
// String example
https://example.com/api/v1/cars?filter=licensePlate eq 'IO04246'
```

```
// GUID example
https://example.com/api/v1/cars?filter=id eq 87976CD8-F59A-40FA-8166-89F0A7FEADB2
```
## Order By
With the order by option you can specify the property on which the collection should be ordered.

```
https://example.com/api/v1/cars/brands?orderby=name
```
> Note that you can only order by one property.

## Page
With the page option you can specify which page of the collection should be returned. By default the first page is returned.

```
https://example.com/api/v1/cars/brands?page=5
```
## PageSize
With the page size option you can specify the size of the page that should be returned.

```
https://example.com/api/v1/cars/brands?page=2&pageSize=50
```

## Select
With the select option you can specify which properties should be returned to make JSON calls faster.

```
https://example.com/api/v1/cars/brands?select=id,name
```

## Sort Order
With the sort order option you can specify if the collection should be ordered ascending or descending.

```
https://example.com/api/v1/cars/brands?orderBy=name&sortOrder=desc
```

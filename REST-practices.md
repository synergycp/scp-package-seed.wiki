The SynergyCP API is laid out in a RESTful format. Below are some helpful recommendations for sticking to this format.

## Lists
Lists extend `App\Http\Requests\ListRequest` which handles validation of the request and ordering of the list. It can also be used for simple filtering. To add an order, add an item to the `$this->orders` in the `boot()` method of the extended class (see [ReportListRequest](https://github.com/synergycp/scp-package-abuse/blob/master/app/Report/ReportListRequest.php) from the Abuse Package for an example).

```php
$this->orders = [
    // nickname input will be ordered as 'nickname' column automatically.
    'nickname',
    
    // 'client' order will run the Closure:
    'client' => function ($query, $order) {
        // You could do a join here, for instance.
        $query->orderBy('client_id', $order);
    },
];
```
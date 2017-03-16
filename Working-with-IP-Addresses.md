## `App\Ip\IpService`
Create `IpAddress` objects out of strings.

```php
$ips = app(App\Ip\IpService::class);
$text = implode("\n", [
    "some useless text 1.1.1.1",
    "more useless stuff 1.2.3.4, 1.2.3.4/29",
]);
$result = $ips->find($text)->map(_call('__toString'))->all();
$result = [
    "1.2.3.0/29",
    "1.1.1.1",
    "1.2.3.4",
];
```

```php
$result = $ips->make("127.0.0.1");
$result->forDB(); // == \DB::raw("X'".$result->hex()."'")
$result->hex(); // == '7f000001'
$result->str(); // == (string) $result == '127.0.0.1'
$result->binary(); // == inet_pton('127.0.0.1') == "\x7F\0\0\x01"
$result->asLong(); // == 2130706433
```
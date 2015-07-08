Welcome to the `drupal-pi` wiki!

## Benchmarks

Here are some benchmarks of Drupal 8 running on the Raspberry Pi 2 on PHP 5.4 (all tests using standard profile on the front page with the login block disabled, using Drupal 8 HEAD as of June 23, 2015):

### `wrk` 30s load test

```
$ wrk -t2 -c4 -d30s http://geerpitwo/
Running 30s test @ http://geerpitwo/
  2 threads and 4 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   137.05ms  240.79ms   1.89s    95.06%
    Req/Sec    23.39      6.65    40.00     91.07%
  1325 requests in 30.08s, 16.87MB read
Requests/sec:     44.05
Transfer/sec:    574.41KB
```

**Result**: 44.05 requests/second

**Comparison**:

Device / Specs | PHP Version | Result
-------------- | ----------- | ------
Raspberry Pi model 2 B (4 CPU) | PHP 5.4 | 44.05 req/s
Raspberry Pi model 2 B (4 CPU) | PHP 5.6 | 73.25 req/s
Raspberry Pi model 2 B (4 CPU) | PHP 7.0.0 beta1 | 121.01 req/s
Raspberry Pi model 1 B+ (1 CPU) | PHP 5.4 | 7.86 req/s
MacBook Air i7 (4 CPU, Drupal VM) | PHP 5.5 | 370 req/s

### `ab` authenticated session test

```
$ ab -n 100 -c 4 -C "SESSCOOKIE=VALUE-HERE" http://geerpitwo/
This is ApacheBench, Version 2.3 <$Revision: 1604373 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking geerpitwo (be patient).....done


Server Software:        nginx/1.6.2
Server Hostname:        geerpitwo
Server Port:            80

Document Path:          /
Document Length:        22207 bytes

Concurrency Level:      4
Time taken for tests:   29.667 seconds
Complete requests:      100
Failed requests:        0
Total transferred:      2355800 bytes
HTML transferred:       2220700 bytes
Requests per second:    3.37 [#/sec] (mean)
Time per request:       1186.685 [ms] (mean)
Time per request:       296.671 [ms] (mean, across all concurrent requests)
Transfer rate:          77.55 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        2   31 102.1      4     444
Processing:   960 1146 110.2   1131    1510
Waiting:      955 1139 110.1   1120    1502
Total:        962 1177 147.7   1139    1689

Percentage of the requests served within a certain time (ms)
  50%   1139
  66%   1170
  75%   1238
  80%   1288
  90%   1386
  95%   1513
  98%   1617
  99%   1689
 100%   1689 (longest request)
```

**Result**: 3.37 requests/second (30 req/s on MBA i7/Drupal VM)

Device / Specs | PHP Version | Result
-------------- | ----------- | ------
Raspberry Pi model 2 B (4 CPU) | PHP 5.4 | 3.37 req/s
Raspberry Pi model 2 B (4 CPU) | PHP 5.6 | 5.96 req/s
Raspberry Pi model 2 B (4 CPU) | PHP 7.0.0 beta1 | 10.52 req/s
Raspberry Pi model 1 B+ (1 CPU) | PHP 5.4 | 0.58 req/s
MacBook Air i7 (4 CPU, Drupal VM) | PHP 5.5 | 30 req/s
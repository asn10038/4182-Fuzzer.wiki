# IP Layer Fuzzing Details
---

### Fuzzing Overview and Design Decisions
The IP Layer fuzzing works by creating a TCP connection and then sending IP layer fuzzed packets. If you close and reopen the connection you may need to use a different port number. 

### Fields to Fuzz
The IP Layer fuzz's the following fields:
* `version`
* `ihl` -- internet header length
* `tos` -- type of service
* `len` -- total length
* `id` -- packet id
* `frag` -- fragment offset
* `ttl` -- time to live
* `proto` -- protocol


### Default Tests

### Custom Tests
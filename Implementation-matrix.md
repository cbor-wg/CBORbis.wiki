D = Decode
E = Encode

| Feature                     | TinyCBOR | node-cbor | cbor-ruby | impl4 | PeterO.Cbor |
|-----------------------------|----------|-----------|-----------|-------|-------------|
| Major type 0 (uint)         |          | DE        |           |       | DE          |
| Major type 1 (nint)         |          | DE        |           |       | DE          |
| Major type 2 (bstr)         |          | DE        |           |       | DE          |
| Major type 3 (tstr)         |          | DE        |           |       | DE          |
| Major type 4 (array)        |          | DE        |           |       | DE          |
| Major type 5 (map)          |          | DE        |           |       | DE          |
| Major type 6 (tag)          |          | DE        |           |       | DE          |
| Major type 7 (simple)       |          | DE        |           |       | DE          |
| Float16                     |          | DE        |           |       | D           |
| Float32                     |          | DE        |           |       | DE          |
| Float64                     |          | DE        |           |       | DE          |
| Indefinite length array/map |          | D         |           |       | D           |
| Indefinite length string    |          | D         |           |       | D[1]        |
| Canonical CBOR              |          | DE        |           |       | D           |
| Tag 0                       |          | D         |           |       | DE[2]       |
| Tag 1                       |          | DE        |           |       |             |
| Tag 2                       |          | DE        |           |       |             |
| Tag 3                       |          | DE        |           |       |             |
| Tag 4                       |          | DE        |           |       |             |
| Tag 5                       |          | D         |           |       |             |
| Tag 21                      |          |           |           |       |             |
| Tag 22                      |          |           |           |       |             |
| Tag 23                      |          |           |           |       |             |
| Tag 24                      |          |           |           |       |             |
| Tag 32                      |          | DE        |           |       |             |
| Tag 33                      |          |           |           |       |             |
| Tag 34                      |          |           |           |       |             |
| Tag 35                      |          | DE        |           |       |             |
| Tag 36                      |          |           |           |       |             |
| Tag 55799                   |          |           |           |       |             |


[1]: There appears to be code to implement this, but I have not figured out how to make it run.
[2]: Difference of opinion w/ Joe - I ended up with 0("2017-07-14T02:40:00Z") as the encoded string - note no partial seconds.


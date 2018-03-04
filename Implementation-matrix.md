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
| Tag 0                       |          | D         |           |       | DE          |
| Tag 1                       |          | DE        |           |       | DE          |
| Tag 2                       |          | DE        |           |       | DE          |
| Tag 3                       |          | DE        |           |       | DE          |
| Tag 4                       |          | DE        |           |       |             |
| Tag 5                       |          | D         |           |       | DE          |
| Tag 21                      |          |           |           |       |             |
| Tag 22                      |          |           |           |       |             |
| Tag 23                      |          |           |           |       |             |
| Tag 24                      |          |           |           |       |             |
| Tag 32                      |          | DE        |           |       | DE          |
| Tag 33                      |          |           |           |       |             |
| Tag 34                      |          |           |           |       |             |
| Tag 35                      |          | DE        |           |       | DE          |
| Tag 36                      |          |           |           |       |             |
| Tag 55799                   |          |           |           |       |             |


[1]: There appears to be code to implement this, but I have not figured out how to make it run.




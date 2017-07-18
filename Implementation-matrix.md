D = Decode
E = Encode

| Feature                     | TinyCBOR | node-cbor | cbor-ruby | impl4 |
|-----------------------------|----------|-----------|-----------|-------|
| Major type 0 (uint)         |          | DE        |           |       |
| Major type 1 (nint)         |          | DE        |           |       |
| Major type 2 (bstr)         |          | DE        |           |       |
| Major type 3 (tstr)         |          | DE        |           |       |
| Major type 4 (array)        |          | DE        |           |       |
| Major type 5 (map)          |          | DE        |           |       |
| Major type 6 (tag)          |          | DE        |           |       |
| Major type 7 (simple)       |          | DE        |           |       |
| Float16                     |          | DE        |           |       |
| Float32                     |          | DE        |           |       |
| Float64                     |          | DE        |           |       |
| Indefinite length array/map |          | D         |           |       |
| Indefinite length string    |          | D         |           |       |
| Canonical CBOR              |          | DE        |           |       |
| Tag 0                       |          | D         |           |       |
| Tag 1                       |          | DE        |           |       |
| Tag 2                       |          | DE        |           |       |
| Tag 3                       |          | DE        |           |       |
| Tag 4                       |          | DE        |           |       |
| Tag 5                       |          | D         |           |       |
| Tag 21                      |          |           |           |       |
| Tag 22                      |          |           |           |       |
| Tag 23                      |          |           |           |       |
| Tag 24                      |          |           |           |       |
| Tag 32                      |          | DE        |           |       |
| Tag 33                      |          |           |           |       |
| Tag 34                      |          |           |           |       |
| Tag 35                      |          | DE        |           |       |
| Tag 36                      |          |           |           |       |
| Tag 55799                   |          |           |           |       |



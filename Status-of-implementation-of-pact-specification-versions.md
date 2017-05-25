The following table displays the status of the various pact specifications that Pact-JVM supports.

| Version | Description | Status |
|---------|-------------|--------|
| V1 | Matching by equality | :white_check_mark: |
| V1 | Matching by PactTerm | :x: |
| V1 | Query strings are matched using basic string equality | :x: |
| V1.1 | Matching by equality | :white_check_mark: |
| V1.1 | Matching by PactTerm | :x: |
| V1.1 | Query strings must have the same key-value pairs. Keys can be present in any order, but when the same key occurs multiple times, the values must be in the same order. | :white_check_mark: |
| V2 | Matching by equality | :white_check_mark: |
| V2 | Matching by type | :white_check_mark: |
| V2 | Matching arrays by example (each like, min, max) | :white_check_mark: |
| V2 | Matching by V2 matcher in Bodies | :white_check_mark: |
| V2 | Matching by V2 matcher in Paths | :white_check_mark: |
| V2 | Matching by V2 matcher in Headers | :white_check_mark: |
| V2 | Matching by V2 matcher in Query | :white_check_mark: |
| V3 | messages for services that communicate via event streams and message queues | :white_check_mark: |
| V3 | Query strings are stored as Map instead of strings | :white_check_mark: |
| V3 | Allow multiple provider states with parameters | :white_check_mark: |
| V3 | Allow arrays of matchers to be defined against a matcher path | :white_check_mark: |
| V3 | Example generators | :white_check_mark: |
| V3 | Allow schemas to be defined request, response and message content | :x: |
| V3 | Matching times and dates in a cross-platform manner | :x: |

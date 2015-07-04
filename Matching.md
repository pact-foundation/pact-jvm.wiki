Matching requests and responses with Pact-JVM
---------------------------------------------

To understand the basic rules of matching, see [Matching Gotchas](https://github.com/realestate-com-au/pact/wiki/Matching-gotchas).
For example test cases for matching, see the [Pact Specification Project, version 2](https://github.com/bethesque/pact-specification/tree/version-2).

By default, Pact-JVM will use string equality matching following Postel's Law. This means
that for an actual value to match an expected one, they both must consist of the same
sequence of characters. For collections (basically Maps and Lists), they must have the
same elements that match in the same sequence, with cases where the additional elements
in the actual collection are ignored.

## Matching Bodies

## Matching Paths

## Matching Queries

## Matching Headers

## Matching Status Codes

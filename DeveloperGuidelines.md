Work in progress notes for developers. Consider these to be more rules than guidelines.

### Ordering of ComputeNode method declarations

The ComputeNode methods are always declared in this order - affects(), hash() and then compute(). This also applies to the various more specific affects*(), hash*() and compute*() methods defined on derived classes. This matches the order in which they will be called during operation (dirty propagation via affects(), then hash computation/cache lookup using hash(), then compute using compute() if the lookup fails) and aids understanding of the code. In cpp files, place the corresponding compute*() method immediately underneath the appropriate hash*() method. This makes it easier to verify that the hash has the appropriate content for the compute.

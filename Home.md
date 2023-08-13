Providing primitives for better managing massive goroutines.

Primitive 1: 
Support tree structures of the goroutine hierarchy.

Primitive 2:
Support tagging goroutines with names and sequence numbers,
*Support auto-increment of sequence numbers
Support explicitly assigning goroutines to a parent process. By default, the parent should be main().
The goroutines whose parents are not main() are called transient goroutines, which will be exited when their parent finishes.

Primitive 3:
Support explicitly closing goroutines by names and sequence numbers(use comparison to identify a group of goroutines)

Primitive 4:
Support displaying tree structure with specified root and depth.


For Example:

Hierarchy of goroutines 

                                                        main()

                               /                                                           \

                           Server1()                                                     Server2()

                         /         \                                                    /         \

                     Heartbeats1()   ...                                          Heartbeats2()   ...

            /                     \                                            /                 \

   Heartbeats1:Server2()     Heartbeats2:Server3()    ....           Heartbeats2:Server1()   Heartbeats2:Server3() ....


More
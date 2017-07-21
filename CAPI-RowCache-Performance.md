This page shows the performance results of CAPI-RowCache. We ran read-100% and read-80%/update-20% workloads in the [Yahoo! Cloud Serving Benchmark](https://github.com/brianfrankcooper/YCSB). The data set was stored in a NVMe flash card and was 200-GB large.  The machine had 64-GB main memory, and Cassandra's original RowCache did not help because it could not cache the entire data set.

![CAPI-RowCache YCSB results of read 100%](https://ibm.box.com/s/pcdiyvppkagz31qx2ajsux26u3d4bpzo)

![CAPI-RowCache YCSB results of read 80%/update20%](https://ibm.box.com/s/9k37lhsmbzsps3zb2oohfp8csxzhvk17)
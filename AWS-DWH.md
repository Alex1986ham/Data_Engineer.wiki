Amazon Redshift TEchnology

Most relational databases execute multiple queries in paralle if they have access to many cores/servers. However, every query is always executed on a single CPU of a single machine. Thats ok for OLTP.

Massively Parallel Processing (MPP):
databases prallelize the executioni of one query on multiples CPUs/machines. How? A table is partitioned and partitions are processed in parallel on many CPUs.
So Amazon Redshif is a cloud-managed, column- oriented, MPP database.

Other products like Redshift are Teradata, Aster, Oracle ExaData and Azure SQL.



- The total number of nodes in a Redshift cluster is equal to: The number of AWS EC" instances used in the cluster.
- Each slice in a Redshift cluster is: At least 1 CPU with dedicated storage and memory for the slice.

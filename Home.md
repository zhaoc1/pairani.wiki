## Compute Architecture And Philosophy

We build on AWS Batch and S3 to achieve elastic scaling for our workloads.  Our goal is to reduce time to results without increasing cost.  With AWS Batch, less is more -- we use only a small subset of its features, but use it well.

### Economies Of Scale

We amortize high init costs (e.g. large reference downloads) and minimize I/O by using large instances with a lot of RAM.  We use two queues:

  * The `pairani` queue is backed by a single homogeneous compute environment consisting entirely of high-resource instances, ideal for jobs with 

      * large memory requirements
      * substantial init costs
      * high parallelism

  * The `pairani-small` queue is backed by a single homogenous compute environment consisting entirely of low-resource instances, which we use for longer-running jobs with inherently low degree of parallelism.

We match our Batch queues to compute environments 1:1, side-stepping all prioritization and scheduling features of AWS Batch.  When we submit a job to a queue, we know exactly what type of instance it will run on, and that it can use that entire instance.

###  No Container Packing

We match our jobs to instances 1:1, opting out of the container packing features of AWS Batch.  That way, each of our jobs may use all the resources of the instance it's running on -- including "local" NVME devices, where big reference downloads left behind by a job may be used by subsequent jobs.

###  Test Small, Scale Big

We follow reasonable test practices -- we try our computations on a subset of input in order to catch most bugs before the computation executes at scale.

When ready, we take full advantage of AWS scale by briefly increasing minCapacity on the compute environments in order to ensure as many jobs as possible will run in parallel.

###  Compute And Stream Directly To/From S3

When possible, our jobs stream data directly from/to S3.  Downloading to a file makes sense only for reference data that will be used multiple times.

###  LZ4 > GZIP > BZIP2

Bandwidth is plentiful when streaming from S3.   Decompression speed is more valuable than compression ratio.

## Managing Container Images

## Submitting Jobs
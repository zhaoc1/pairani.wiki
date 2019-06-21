## Compute Architecture And Philosophy

We build on AWS Batch, but substantially restrict our use of its features in ways that maximize productivity and minimize costs for our workloads.

*  We use larger instances for jobs with 

      * high memory requirements
      * substantial init costs (such as large reference downloads)
      * high parallelism

   We submit these jobs to our high-resource queue and compute environment, `pairani`.

   Using larger instances for these jobs tends to amortize their init costs over more computation.

*  We use smaller instances for longer-running jobs with inherently low degree of parallelism.

   We submit these jobs to our low-resource queue and compute environment, `pairani-small`.

We match our jobs to instances 1:1, opting out of the container packing features of AWS Batch.  Each of our jobs may use all the resources of the instance it's running on, including all "local" NVME devices.  Big static reference downloads may persist on an instance from one job to the next.

We match our queues to compute environments 1:1, opting out of the prioritization and scheduling features of AWS Batch.  The `pairani` queue is backed by a single homogeneous compute environment consisting entirely of high-resource instances.  Similar with `pairani-small`.  When you submit a job to a queue, you know exactly what type of instance it will run on, and that it can use that entire instance.

We measure and monitor utilization before and after a computation is submitted to run in AWS Batch;  that way we know the optimal instance size for each job.

We follow reasonable test practices -- we try our computations on a subset of input in order to catch most bugs before the computation executes at scale.

We take full advantage of AWS scale for computations that have been so validated.  Our goal is to accelerate discovery, and parallel execution at scale is key.

## AWS Batch Setup



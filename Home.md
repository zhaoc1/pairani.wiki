## Compute Architecture And Philosophy

We build on AWS Batch, but substantially restrict our use of its features in ways that maximize productivity and minimize costs for our workloads.

*  We use larger instances for jobs with high memory requirements, substantial init costs, or inherently high parallelism.  This amortizes init costs over more computation.  We submit these jobs to our high-resource queue and compute environment, called `pairani`.

*  We use smaller instances for longer-running jobs with inherently low degree of parallelism.  We submit these jobs to our low-resource queue and compute environment, called `pairani-small`.

We match our jobs to instances 1:1, opting not to use the container packing features of AWS Batch.  Each of our jobs may use all the resources of the instance it's running on, including all "local" NVME devices.  Big static reference downloads may persist on an instance from one job to the next.

We match our queues to compute environments 1:1, opting (at least so far) not to use the prioritization and scheduling features of AWS Batch.  The `pairani` queue targets a single homogeneous compute environment consisting entirely of high-resource instances.  Similar with `pairani-small`.  When you submit a job to a queue, you know exactly what type of instance it will run on, and that it can use that entire instance.

We measure and monitor utilization before and after a computation is submitted to run in AWS Batch;  that way we know the optimal instance size for each job.

We follow reasonable test practices -- we try out our computations on a subset of input in order to catch most bugs before the computation executes at scale.

We take full advantage of AWS scale for computations that have been so validated.  Our goal is to accelerate discovery, and parallel execution at scale is key.

## AWS Batch Setup



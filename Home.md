## Compute Architecture

We build on [AWS Batch](https://aws.amazon.com/batch/) and [S3](https://aws.amazon.com/s3/) to achieve elastic scaling for our workloads.  Our goal is to reduce time to results without noticeably increasing cost.  With AWS Batch, we have found that less is more -- we use only a small subset of its features, helping achieve predictable and consistent performance.

### Economies Of Scale

With compute nodes, on the other hand, we have found that _more_ is more.  We amortize high init costs (e.g. large reference downloads) and minimize I/O by using large instances with a lot of RAM.

We match our Batch queues to compute environments 1:1, side-stepping all prioritization and scheduling features of AWS Batch.  When we submit a job to a queue, we know exactly what type of instance our job will run on, and that it will be the only job running on that instance.

  * The `pairani` queue is backed by a single homogeneous compute environment consisting entirely of high-resource instances, ideal for jobs with 

      * large memory requirements
      * substantial init costs
      * high parallelism

  * The `pairani-small` queue is used for longer-running jobs with inherently low degree of parallelism, and backed by a separate compute environment.


###  Little To No Container Packing

In the high resource `pairani` queue, we match jobs to instances 1:1, opting out of the container packing features of AWS Batch.  That way, each of our jobs may use all the resources of the instance it's running on -- including "local" NVME devices, where big reference downloads left behind by a job may be used by subsequent jobs.

In the low resource `pairani-small` queue, we follow the same philosophy initially, but we leave open the possibility of container packing once we develop infra to cache and share reference data amongst multiple small jobs running on the same instance.


###  Test Small, Scale Big

We follow reasonable test practices -- we try our computations on a subset of input in order to catch most bugs before the computation executes at scale.

When ready, we take full advantage of AWS scale by briefly increasing minCapacity on the compute environments in order to ensure as many jobs as possible will run in parallel.

###  Compute And Stream Directly To/From S3

When possible, our jobs stream data directly from/to S3.  Downloading to a file makes sense only for reference data that will be used multiple times.

###  LZ4 > BZIP2 > GZIP

Bandwidth is plentiful when streaming from S3.   Decompression speed is more valuable than compression ratio.

## Managing Container Images

The [Dockerfile](https://github.com/czbiohub/pairani/blob/master/Dockerfile) in this repo brings together all tools needed by our jobs. 

Running the following command will build a Docker image from that and output the image id, which would look something like `9e2751db0b14`.
```
docker build .
```
In order to use this docker image with AWS Batch, we need to upload it into the [AWS Elastic Container Registry](https://aws.amazon.com/ecr/) called `pairani` that we have created by running
```
aws ecr create-repository --repository-name pairani
```
We may query AWS for some important details about that repository via the command
```
aws ecr describe-repositories --repository-name pairani
```
The answer would be something like
```
{
    "repositories": [
        {
            "repositoryArn": "arn:aws:ecr:us-west-2:NNNNNNNNNNNN:repository/pairani",
            "registryId": "NNNNNNNNNNNN",
            "repositoryName": "pairani",
            "repositoryUri": "NNNNNNNNNNNN.dkr.ecr.us-west-2.amazonaws.com/pairani",
            "createdAt": 1561082524.0
        }
    ]
}
```
where `NNNNNNNNNNNN` would be the actual repository Id.   We need these details in order to upload the docker image we've built above into the repository.  The steps are as follows.

*  First, tag the docker image with the `repositoryArn` value above, appending `:latest` to it.   You will need the image id output by docker build, which in our example above was `9e2751db0b14`.   The command would like like this:
```
docker tag 9e2751db0b14 NNNNNNNNNNNN.dkr.ecr.us-west-2.amazonaws.com/pairani:latest
```

* Next, before you can upload the image, you must authenticate to ECR.  This is done via the command
```
aws ecr get-login --region us-west-2 --no-include-email
```
The output of that command would be another command that you must copy/paste and execute.  It would look like
```
docker login -u AWS -p <......very long key......> https://NNNNNNNNNNNN.dkr.ecr.us-west-2.amazonaws.com
```

* Finally, you can upload the docker image by running
```
docker push NNNNNNNNNNNN.dkr.ecr.us-west-2.amazonaws.com/pairani:latest
```

These steps need to be repeated when you change the Dockerfile and rebuild the image.

## Submitting Jobs
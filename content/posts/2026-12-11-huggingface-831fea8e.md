---
title: Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets
title_original: Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets
date: '2026-12-11'
source: Hugging Face Blog
source_url: https://huggingface.co/blog/hf-s3ream
author: ''
summary: '[翻译失败，原文如下]


  # Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets


  Today we introduce hf-s3ream, a tool that copies data from an AWS...'
categories:
- 未分类
tags: []
draft: false
translated_at: '2026-12-11T17:27:11.081217'
---

[翻译失败，原文如下]

# Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets

Today we introduce hf-s3ream, a tool that copies data from an AWS S3 bucket into aHugging Face Storage Bucket. You can start it from a terminal or from a web page. The copy itself runs onHF Jobs, billed by the minute. Many jobs share the work, so the data moves fast from cloud to cloud, and none of it goes through your laptop or your network.

hf-s3ream is built for large datasets: many terabytes, and hundreds of thousands of files. It is open source, and it is the tool we suggest to partners who bring large datasets from S3.

To use it from a terminal, install it as an extension of thehfCLI, and start a copy:

```bash

curl -LsSf https://hf.co/cli/install.sh | bash


hf extensions install glutamatt/hf-s3ream


hf s3ream s3://my-bucket/my/prefix/ hf://buckets/my-org/my-bucket

```

You can also start it from your browser: thehf-s3ream Spaceis the web interface of the tool, on Hugging Face. There is nothing to install. A live graph shows the copy's progress and its cost.

If you close the terminal or the browser tab, the copy keeps going. To follow it again later, runhf s3ream attachfrom any terminal, or open the Space again with the same address, which names the copy.

Before starting, both show you a plan with the estimated time and cost. Then many copy jobs run in parallel, and the tool checks the destination once they're done. These jobs write withXet, the storage system of the Hub, which uploads only the chunks that the storage does not have yet. So when a part of the copy fails and starts again, or when you run the copy again, the data already stored is not uploaded again. In our largest test, hf-s3ream copied more than 1,000 TiB across 11.7 million files in less than 6 hours, for less than $1 of Jobs per TiB.

## When to use hf-s3ream

Say your data is in S3 and you want it in aHugging Face Bucket. Today there are three common ways to move it:

- Mount the S3 bucket withmount-s3and runhf sync.This is the usual starting point. It needs no local disk, and since the data goes through the Xet client, only new chunks get uploaded.
- Use rclone with the Hub's S3-compatible gateway.It doesn't need a local disk either, but it sends every byte.
- Run a script in a job.This works for a folder of moderate size if you don't want to manage a machine.

With a mount or with rclone, the data goes through a machine that you run. That is fine for a few hundred gigabytes, but for tens of terabytes it becomes hard work: you must choose the machine, keep it running for hours or days, and watch it, and if something fails, you start the copy again. The network card of this machine also limits the speed.

For a very large S3 folder, hf-s3ream removes the machine. Each copier is a job with its own path from S3 to the bucket, so more copiers copy more data at the same time. This works until another limit stops it: one very large file, a very large number of small files, or the storage itself.

Likehf sync, hf-s3ream writes with Xet, the storage system of the Hub. Xet cuts files into chunks, andsends only the chunks that the storage does not have yet. If you run the copy a second time with--skip-existing, it skips the files that are already in the bucket with the same size.

Ifhf syncor rclone already works for you, keep it.They are simpler, and hf-s3ream is for the cases where the machine in the middle is the problem.

## Two ways to start the same copy

You can use hf-s3ream from a terminal, with the CLI, or from your browser, with the Space. Both start the same jobs, with the same plan and the same check at the end, so choose the one you like:

Both follow the same three steps:

1. The plan.A small test job, the "dry-run", lists the source from the Hugging Face side, which also checks that the jobs can really read it. It finds the AWS region of the bucket, counts the files and the bytes, and proposes a plan: the machine type of the copiers, how the work is cut into parts, how many copiers can run at the same time, a time limit, and the expected time and cost. On a very large bucket, it lists for two minutes only and makes the plan from that part, so the time and cost it shows are a minimum. If the destination bucket does not exist, the tool creates it as a private bucket: the CLI does it after you confirm, and the Space when you clickAnalyze.
2. The copy.Once you confirm, a single "planner" job starts and runs the whole copy. While it runs, you see the bytes and files copied, the number of copiers, and the cost so far. You can close the terminal or the browser tab: the copy keeps going. You can also stop it at any time, from the CLI, the Space or your Jobs page (see below).
3. The check.When all copiers are done, the planner lists the destination and compares it with the plan: first the number of files and bytes in each part, then the names and sizes where they differ. It does not compare the content of the files, as there is no checksum. You get the result, with the files and bytes copied and the cost. If files are missing, the planner's log names up to ten of them, with the command that copies each incomplete part again, and the Space shows these names too. More details:Verification.

Your Hugging Face account needs a positivecredit balance. Pre-paid credits count, and so do the monthly credits of a PRO, Team or Enterprise plan. A public source needs no AWS key at all, for example the buckets of theAWS Open Data registry.

### The hf-s3ream CLI

hf s3reamis an extension of thehfcommand line, and it uses yourhf auth logintoken. It takes the AWS credentials from your environment or from your AWS CLI profile (SSO too), and for a public bucket, you add--no-sign-request.

```bash
hf extensions install glutamatt/hf-s3ream
hf s3ream s3://my-bucket/my/prefix/ hf://buckets/my-org/my-bucket/some/path

```

Each file keeps its path below the source folder:my/prefix/a/b.binbecomessome/path/a/b.binin the bucket.

- --dry-runstops after the plan. It copies nothing and creates nothing.
- During the copy, pressdto leave it while it continues. Later, from the same machine or another one,hf s3ream attach <run>follows the copy again until its end.statusshows where the copy is andstopstops it, also for a copy that you started in the browser.
- For scripts and AI agents:--jsonprints one JSON event per line.--yesstarts without a question.--detachreturns as soon as the copy has started.--max-costrefuses to start if the cost is higher than your budget.
- --namespace my-orgruns the jobs in an organization, and bills them to it.

All options and exit codes are in theCLI README.

![hf s3ream in a terminal: the plan with its time and cost, then the live progress](/images/posts/76fba4b755b3.png)

The figures of a copy of public NOAA data (30.2 TiB, 756,592 files, 17 min). The names are examples.

### The hf-s3ream Space

TheSpaceis a static page with no server of its own: your browser talks directly to the Hugging Face API. Sign in with Hugging Face, type the source and the destination, then AWS keys that can read the source. For a public source, switch onPublic bucketinstead, and the Space sends no keys at all.

- Analyzeshows the plan. If the bucket already exists, the Space also shows whether it is public or private, so check it before you copy private data.
- Run copystarts the planner, and the Space draws the whole copy on one live graph, with the cost of each job read from your billing.
- At the end, the Space shows the result of the check, and one more line gives the total: the copier jobs, the billed minutes, the cost, and the cost per TiB copied.
- Stop copystops the copy while the tab is open. The address in your browser then names the copy: open it again, even after you close the tab, and the Space shows the copy again, from its start. You can also follow it withhf s3ream attachor on yourJobs page.

[翻译失败，原文如下]

![The Space during a copy: the throughput grows as the fleet grows, with the files, the time left and the cost so far](/images/posts/41fbd981d8d8.png)

The demo mode of the Space, which replays a copy of 32.9 TiB of public NOAA data. Its costs are not real.

To stop a copy from anywhere, cancel the planner job on yourJobs page: the planner then cancels its copiers, and a copier also cancels itself when its planner has ended. Files that are already copied stay in the bucket. To finish the copy later, run it again with--skip-existing(Skip existingin the Space), so that the files already there with the same size are skipped.

A source that grows during the copydoes not make the copy fail. The planner lists the source once, at the start, so files that arrive after this list are not copied. They do not count as a failure, and the end of the copy says how many there are. To copy them, run the copy again with--skip-existing: the CLI prints the command, and in the Space, you switch onSkip existing. Theuser guideand thedesign pagegive the details.

## One petabyte from S3

On 10 December 2026, I copied one of our own S3 buckets, with model checkpoints from past training runs, into a Hugging Face Bucket, with the default settings. The storage had never seen this data, so every byte was uploaded.

- 11.7 million files, 1,017 TiB, about 90 MiB per file
- 5 h 40 min from the start of the planner to its end
- 16 → 64 copiers: about 50 GiB/s on average, and 70 GiB/s at the peak
- no failed range: when one copier lost its machine, the planner started it again
- verified: the bucket has the same files and bytes as the source

Before this, I tested the tool on four folders of public satellite images (NOAA's GOES satellites, 8 to 33 TiB, files of 40 to 50 MiB). The graphs below come from these copies.

### What to expect for your bucket

![Throughput against copiers running](/images/posts/f8cab78c18a2.png)

Two copies of NOAA data that the storage had never seen (GOES-18, years 2023 and 2024), so every byte was uploaded and checked. The speed was measured while the number of copiers grew: up to about 40 copiers, each new copier adds about 1.1 GiB/s, and above about 45 copiers, the speed stays near 43 GiB/s.

Two limits decide the time of a copy:

- The bytes.On these copies, each copier sent about 1.1 GiB/s. A copy starts with 16 copiers and adds 4 each minute while throughput keeps growing, up to 64 at the same time.
- The files.The destination registers about 1,000 files per second for each bucket, and this is the flat part of the graph: 43 GiB/s of files of about 42 MiB is about 1,000 files per second. With small files, this is the limit, even with more copiers: 10 million files, for example, take about three hours.

In the petabyte copy, files of about 90 MiB kept the rate below 1,000 files per second, so the speed grew with the copiers up to the maximum of 64: about 1.1 GiB/s each.

The time of a copy is about the longer of these two times, and the dry-run does this calculation for you, on your own bucket, with the estimated cost. The actual run may differ, because the speed also depends on how busy the shared storage is at that moment. The figure of 1,000 files per second is the one I measured, and the plan uses it too (The plan).

## How it works

One planner job lists the source once and cuts the list into parts of similar size, called "ranges". It starts one copier job for each range and watches them: if a copier fails, the planner starts it again, and at the end, it checks the result.

The planner never touches the data: each copier reads its own range from S3 and writes it to the bucket. The data stays in memory, and no file is written to a disk. Thearchitecture pagehas a diagram of the jobs and of each step of a copy.

### How many copiers run at the same time

If there are too few copiers, the copy is slow. But each extra copier costs money, and past a certain point it only adds work for the shared storage. So the planner decides the number of copiers while the copy runs:

- Each copier sends as fast as it can.It slows down only when the storage answers "slow down" (errors 429 and 5xx).
- The planner adds copiers only while they help.It measures all the copiers every two minutes, and adds more only while they make the copy faster.
- The planner follows the storage.When more copiers do not make the copy faster, the planner goes back to the best number of copiers that it measured. When the storage answers more slowly, it uses fewer copiers.

![Fleet size and throughput during a 32.8 TiB copy](/images/posts/98316f6de165.png)

A copy of NOAA data: 839,981 files, 32.8 TiB. The number of copiers grows from 16 to 56, but the speed stops near 40 to 44 GiB/s at about 42 copiers. More copiers do not make the copy faster, so the planner goes back to 42 copiers, the best number that it measured. Then no range is left to start, and the last copiers end.

The exact rule, and the reasons for it:Adaptive concurrency.

## Your keys and tokens

Your AWS keys go from your machine (terminal) or from your browser (Space) to the Hugging Face API, which keeps them asencrypted job secrets. The Space has no server of its own, so your keys go nowhere else. The planner gives the keys to each copier, also as encrypted secrets, so you must trust the code that runs in these jobs. The CLI, the Space and the container image are all open source, and every copy runs a pinned release of the image (hf s3ream --versionshows which one).

Still, give the copy the smallest key you can: a read-only key, for the source folder only (s3:ListBucketands3:GetObject), that expires soon but not before the copy ends. A public source needs no key. Here is a minimal IAM policy for the foldermy/prefix/of the bucketmy-bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-bucket",
      "Condition": { "StringLike": { "s3:prefix": ["my/prefix/*"] } }
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/my/prefix/*"
    }
  ]
}

```

With this policy, write the source with a/at the end:s3://my-bucket/my/prefix/. Without it, the list asks for a prefix that the policy does not allow, and the copy stops withAccessDenied. Theuser guidehas the same policy.

The jobs also need a Hugging Face token: yourhf auth logintoken, or the token of your sign-in in the Space. Both can do more than the copy needs, as they can start jobs and create and write repositories and buckets. The token of the Space can also read your billing, and it stays in the secrets of the jobs until it expires, 60 hours after you sign in. The planner needs to start jobs and to write, while the copiers get the same token but only need to write. If you want a token with fewer rights, run the copy as one single program, with a token that cannot start jobs:hf s3ream --localon your machine, or the container in one single job.

## Limits, and when to use something else

[翻译失败，原文如下]

- Small copies.For a few hundred gigabytes,hf syncwith a mount, or rclone, is simpler.
- What is copied.Only the names and the bytes of the files in the folder: S3 versions, metadata, tags and original dates are not copied. The tool adds and replaces files, but it never deletes a file in the destination.
- Some file names.Buckets do not accept every S3 name: see therules for names. Names with an empty part, likea//b, are skipped and counted in the planner's log. Other names that the bucket refuses make their range fail, and the end of the copy says so.
- Buckets that only accept your private network (VPC).HF Jobs run outside your AWS network, so they get a403error, even with valid keys. The dry-run shows this before the copy starts. In this case, runhf s3ream --local(or the container) from a machine inside the private network.
- A source that changes during the copy.The planner lists the source once, at the start. New files are counted separately (see above), but the plan does not follow other changes. So the tool fits migrations, archives and a source that only grows, but not a bucket where files are overwritten.
- Very long copies.The planner job has a time limit of 48 hours at most, and a sign-in in the Space lasts 60 hours, so in the Space, sign in just before you clickRun copy. A planner that stops does not continue later from where it was: run the copy again with--skip-existing.
- Requester Pays and KMS.Requester Pays buckets do not work. Files encrypted with a KMS key also need thekms:Decryptpermission.
- S3 only, for now.Google Cloud Storage has an API like S3, and in a first test, the tool already copied files from a public bucket there, run as one single program. The planner does not support it yet: if you need it, say so in aGitHub issue.

More limits, and what to do: theuser guide.

## What it costs

- HF Jobs, billed to your Hugging Face account by the minute, at thepublished prices. The plan shows an estimate before you start, and during the copy, the CLI and the Space show what the jobs have cost so far, from your billing. With--namespace, the billing of an organization does not give the cost of each job, so the cost shown is an estimate: the minutes of each job, times its price.
- AWS data transfer and requests, billed to the owner of the source bucket. The data that leaves AWS can be the largest cost of a migration, as themigration guidesays, so check it with the AWS prices before you start. With many small files, the requests cost money too. For a public dataset, read the page of the dataset.
- Bucket storageon Hugging Face, at thestorage prices.

## Use case: Common Crawl

Common Crawlgives a free and open copy of the web, called a crawl, and its main copy is in S3. Since April 2026, some crawls are also in a public Hugging Face Bucket,commoncrawl/commoncrawl, as Common Crawlexplains. Common Crawl uses hf-s3ream to copy its recent crawls there: one crawl each month, of about half a million files.

Malte Ostendorff, at Common Crawl, does not use the planner: he runs the container as one single program, in one HF job, for hours. He chose this way because it is simple, the speed is enough for one crawl each month, and he did not want to give the job a token that can start other jobs. He also added the--skip-existingoption to hf-s3ream, so that a stopped copy can start again and skip what is already in the bucket. The planner is for when time is important, and when it is not, one container is enough.

## What I learned when I built it

1. Buckets are very different.One bucket has millions of files of a few kilobytes, and another has a few files of 200 GiB. For small files, the fixed cost of each file takes most of the time, while a huge file is limited by the speed of one copier. So two ranges with the same number of bytes can take very different times, and the planner looks at the share of small files in each range to give each copier its own settings.

2. Reads and uploads must run at the same time.A copier reads the next part of a file while it uploads the current one, so a single large file is not slow. The reader runs on its own, and if it crashes, the crash could look like a normal end of file. So a copier finishes a file only when it got exactly the expected number of bytes.

3. Memory is shared, so share it fairly.At its start, a copier reads its memory limit, makes one pool of memory from it, and gives each big file a fair share of this pool.

4. Each file must be registered.For one bucket, the storage registers about a thousand files per second, so with many small files, more copiers do not finish sooner. The copiers register small groups of files while they upload, and the plan counts the files, not only the bytes.

5. The speed of jobs varies.On the smaller types of jobs, the speed changes a lot from one job to the next, so for big copies, the plan proposes the largercpu-performancetype. It also gives each copier a few minutes of work, because each new copier waits for a machine and pays for every minute that it starts.

## Try it

- A first test, without AWS keys: choose a public bucket in theAWS Open Data registry, and run only the dry-run, which runs one short job on the smallest machine.From your browser: open theSpace, switch onPublic bucket, and clickAnalyze(if the destination bucket doesn't exist yet,Analyzecreates it as a private bucket).From a terminal:hf extensions install glutamatt/hf-s3ream
hf s3ream s3://<public-bucket>/<prefix>/ hf://buckets/<namespace>/<bucket> \
  --no-sign-request --dry-run
- Then copy a small folder of your own bucket, with--max-cost, before the whole bucket.
- The code and the documentation, under the Apache-2.0 license:github.com/glutamatt/hf-s3ream. Start with theuser guide.
- Bugs, questions, ideas:GitHub issues.

A first test, without AWS keys: choose a public bucket in theAWS Open Data registry, and run only the dry-run, which runs one short job on the smallest machine.

- From your browser: open theSpace, switch onPublic bucket, and clickAnalyze(if the destination bucket doesn't exist yet,Analyzecreates it as a private bucket).
- From a terminal:hf extensions install glutamatt/hf-s3ream
hf s3ream s3://<public-bucket>/<prefix>/ hf://buckets/<namespace>/<bucket> \
  --no-sign-request --dry-run

From your browser: open theSpace, switch onPublic bucket, and clickAnalyze(if the destination bucket doesn't exist yet,Analyzecreates it as a private bucket).

From a terminal:

```bash
hf extensions install glutamatt/hf-s3ream
hf s3ream s3://<public-bucket>/<prefix>/ hf://buckets/<namespace>/<bucket> \
  --no-sign-request --dry-run

```

Then copy a small folder of your own bucket, with--max-cost, before the whole bucket.

The code and the documentation, under the Apache-2.0 license:github.com/glutamatt/hf-s3ream. Start with theuser guide.

Bugs, questions, ideas:GitHub issues.

Thanks toDaniel van Strien,Lucain PougetandMalte Ostendorff. Each of them added a feature that they needed: public sources, destination paths, and--skip-existing. Thanks also toRajat Arya, from the Xet team, for the work on the storage side and the feedback on my tests, which shaped the fleet rule.

---

> 本文由AI自动翻译，原文链接：[Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets](https://huggingface.co/blog/hf-s3ream)
> 
> 翻译时间：2026-12-11 17:27

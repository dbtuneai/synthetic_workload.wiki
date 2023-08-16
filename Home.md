# DBtune synthetic workload guide
Updated 2023/08/14


This guide explains how to tune the configuration of PostgreSQL in one of the synthetic benchmarks of [BenchBase](https://github.com/cmu-db/benchbase) using [DBtune](http://www.dbtune.com/). It describes what are the relevant available benchmarks that can be used for this task, how to set up a cloud instance and how to perform a full tuning session with DBtune. The estimated time to set up a tuning session is 30 minutes. 

This synthetic workload guide is separate from the DBtune [user guide](https://app.dbtune.ai/static/media/DBtune_v1.5.3_userguide_PostgreSQL.6f40b77b73c29d47568b.pdf). This guide focuses on how to run an evaluation of DBtune using available synthetic benchmarks. If you have never used DBtune and you want to evaluate it on a synthetic benchmark, we recommend starting with this guide. 


### Setting up a self-managed instance with BenchBase &nbsp;&nbsp;&nbsp;3<br /><br />
* Step 1: Create a cloud instance&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3<br />
  * AWS EC2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3<br />
  * Azure VM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3<br />
  * Other cloud providers&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3<br />
* Step 2: Clone synthetic workload repo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3<br />
* Step 3: Mounting the disk&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3<br />
  * AWS EC2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4<br />
  * Azure VM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4<br />
* Step 4: Run the setup script&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4<br />
* Step 5: Terminal multiplexer&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5<br />
* Step 6: Edit the BenchBase config file&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5<br />
* Step 7: Load synthetic data&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5<br />
* Step 8: Run the synthetic workload&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6<br />
* Step 9: Detach the terminal&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6<br />
* Step 10: Workload warmup&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6<br />

**Start the tuning session with DBtune&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6<br />
**Should I tune for throughput or query runtime?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7<br />
**Choosing the BenchBase benchmark&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7<br /><br />

## Setting up a self-managed instance with BenchBase<br />
### Step 1: Create a cloud instance<br />
Use Ubuntu 20.04 or Debian, since these are the operating systems we have setup scripts for. DBtune also supports other operating systems, see the DBtune [user guide](https://app.dbtune.ai/static/media/DBtune_v1.5.3_userguide_PostgreSQL.6f40b77b73c29d47568b.pdf) for more information. <br />
#### AWS EC2
We recommend creating an m5d.xlarge instance.<br />
 
#### Azure VM
We recommend creating a Standard_D4s_v3 instance with an added SSD on Microsoft Azure.<br />
Attach a disk by selecting the Create and attach a new disk option with disk tier P15, which includes a Storage type called Premium SSD LRS, size of 256 GB and Max IOPS 1100. 

#### Other cloud providers
Cloud providers all differ to some extent but any instance which roughly corresponds in size, e.g., CPU, RAM, disk type and IOPS, with a different cloud provider should also work for the scope of this guide.

### Step 2: Clone synthetic workload repo<br />
Clone DBtune's synthetic workload repo on your cloud instance — Input your GitHub username and personal access token when prompted to. This repo supports instructions for both AWS EC2 and Azure VM.


`git clone https://github.com/dbtuneai/synthetic_workload.git`

### Step 3: Mounting the disk<br />
Add the name of the disk you want the database on as an environment variable, so that the setup script can mount that disk to a folder.

#### AWS EC2
On a type-d instance, such as m5d.xlarge, this will be nvme1n1. Run:
export VAR=nvme1n1<br />
#### Azure VM<br />
Run the command: 
lsblk -o NAME,HCTL,SIZE,MOUNTPOINT | grep -i "sd"
and from the output check the name of the unmounted disk, i.e., sdc in this screenshot: <br /><br />
Then run the command: 

`export VAR={name_of_disk}`

### Step 4: Run the setup script<br />
Run the setup script for Ubuntu or Debian from the synthetic_workload folder: 

`cd synthetic_workload`<br />
`source setup_{os}.sh`

This script automates the following steps:<br />
* Mounts the specified disk to a directory.
* Installs relevant packages for the benchmark.
* Installs PostgreSQL 14.
* Installs the BenchBase benchmarking suite.
* Moves the loader script, the runner script and the pre-configured config files into the BenchBase folder.
* Copies the PostgreSQL data directory to the mounted directory and configures the PostgreSQL parameter data_directory accordingly.
* Configures the PostgreSQL parameter max_connections.
* Creates a PostgreSQL user.

### Step 5: Terminal multiplexer<br />
Use terminal multiplexer for data loading and running the workload — It will be useful if you want to disconnect while the benchmark is running and the tuning is being performed. 

`screen`

These are some helpful terminal multiplexer commands:

`screen -ls (to list all the screens)`<br />
`screen -r {id} (to attach the screen)`<br />
`ctrl-a + ctrl-d (to detach the screen)`<br />

### Step 6: Edit the BenchBase config file
Edit the BenchBase config file for the benchmark you want to use: 

`nano benchbase-postgres/config/postgres/sample_{benchmark}_config.xml`

Guidelines for choosing the benchmark setting and for deciding the tuning target, as well as comments on all the available benchmarks in BenchBase can be found in [this](https://docs.google.com/document/d/1CPur2hXgiKpo6KD9Sasp1wnOXtPFDW-QSI9wLuudqxE/edit#heading=h.kr6aje2pmwmy) section below. We recommend using one of the following benchmarks in order of preferences:
* resourcestresser, 
* epinions, 
* chbenchmark.  

The repo comes pre-configured with the config files for these benchmarks. If you are using a different cloud instance than the one recommended above, i.e., m5d.xlarge for AWS EC2 or Standard_D4s_v3 for Azure VM, you must configure the parameter scalefactor accordingly so that the database is significantly larger (e.g., at least 2x larger) than the available RAM memory. Unchanged, these config files will generate a 40 or 80 GB database (80 GB for Epinions), which will work well with m5d.xlarge. The total database size scales linearly with scalefactor. 

### Step 7: Load synthetic data
Run the following command from the benchbase-postgres folder, which was created when you ran the setup.sh script. On EC2 m5d.xlarge with our pre-configured settings resourcestresser takes ~30 minutes to load, epinions ~28 hours and chbenchmark ~80 minutes. On Azure VM these approximate loading times will depend on the attached disk. 

`cd benchbase-postgres`<br />
`python loader.py --benchmark {benchmark}`

### Step 8: Run the synthetic workload 
Run the following command from the benchbase-postgres folder: 

`python runner.py --benchmark {benchmark}`

### Step 9: Detach the terminal
Detach the terminal after starting the workload using this command: 

`press Ctrl-a + Ctrl-d`

### Step 10: Workload warmup
Let the benchmark run for at least 5 minutes before starting the tuning session so that the workload stabilizes. Let it run for 90 minutes if you are running resourcestresser. This warmup period is only needed for the synthetic nature of the BenchBase workload — Real-world workloads wouldn't need this warmup period. 


# Start the tuning session with DBtune
Create and log in on your account at https://app.dbtune.ai/. Follow the instructions in the DBtune [user guide](https://app.dbtune.ai/static/media/DBtune_v1.5.3_userguide_PostgreSQL.6f40b77b73c29d47568b.pdf) at the top left of the screen to set up and start a tuning session.


## Should I tune for throughput or query runtime?
With DBtune you can tune configuration parameters either to optimize overall throughput or to optimize the average query runtime. Note that typically, improving one optimization target will also benefit the other target. However, this choice allows the DBtune optimizer to focus on one optimization objective and provide the best solution for that given optimization target. The three benchmarks we have pre-configured can be tuned both for throughput and for average query runtime.

* Choose throughput if your machine/workload is hitting a bottleneck and, in other words, an increased workload wouldn’t lead to increased overall throughput. This option can help you to increase the overall throughput of your workload.
* Choose average query runtime if your workload is composed of complex queries and you wish to reduce the average runtime of one query. The query runtime can improve even if the machine/workload is not bottlenecked as intensely.

For more information on which optimization objective to choose please refer to the "How to get started" section in the [user guide](https://app.dbtune.ai/static/media/DBtune_v1.5.3_userguide_PostgreSQL.6f40b77b73c29d47568b.pdf). 

## Choosing the BenchBase benchmark
The DBtune service helps to identify bottlenecks of PostgreSQL database instances. In order for  DBtune to improve throughput or query runtime, the workload that is being tuned needs to have some form of bottleneck. This bottleneck is often related to the memory or disk, which can be resolved through a more careful configuration of the database instance. As a consequence, the benchmarks used in this guide should have the following properties:
* Mimic real-world workloads:
  *  Not too simple.
  *  Complex queries.
  *  Not too many writes that make the DB grow in size very quickly — This is unrealistic in real-world workloads.
* Manifest a bottleneck: 
  * The database size is significantly larger than available RAM memory.
  * Have enough threads — Terminals in TPC-C terminology.
* Have a noisy but roughly constant performance trend:
  * The workload stays the same or with minor changes during the tuning. This is the case in real-world workloads which are for example day-time workloads or night-time workloads, where the workload is expected to stay roughly unchanged during those time windows, e.g., day, night.

The ResourceStresser, Epinions, and CH-benCHmark benchmarks all follow these guidelines. We recommend using one of the three pre-configured settings included in our synthetic workload repo for these three benchmarks. When running on an EC2 m5d.xlarge instance no change is required. If you are running on Azure Standard_D4s_v3 with the P15 tier attached disk no benchmark configuration changes are needed for ResourceStresser but we didn't explore the other benchmarks enough to make a firm recommendation.  

1. **ResourceStresser:**: Scalefactor 80,000, terminals 50, weights [0,0,50,50,0,0]. These settings make this benchmark I/O heavy. It loads in 30 minutes. We recommend letting it run for one hour so that the TPS stabilizes, before starting the tuning session. The database size is initially 40 GB. This benchmark is used to stress either CPU, I/O or lock contention, depending on how you configure the weights.
2. **Epinions:** Scalefactor 10,000, terminals 50. This benchmark takes ~26 hours to load — The database size here is 80 GB. This benchmark models an old social network platform and consists of nine different query types.
3. **CH-benCHmark:** Scalefactor 400, terminals 50. Note that this benchmark degrades slightly over time, meaning that the throughput is not stable. This benchmark takes ~80 minutes to load — The database size is 40 GB. This benchmark is a composite benchmark and consists of the TPC-C workload and the TPC-H workload running in parallel on the same tables.


All other benchmarks implemented in BenchBase have some issues that make them less suitable to use for tuning configuration knobs. The following is an analysis of the rest of the BenchBase benchmarks and their limitations: 

* **Twitter** — This benchmark will create a large number of locks which use up a lot of the RAM. DBtune will automatically predict a potential crash and change the configuration of the instance to avoid the machine crashing, so this benchmark is technically safe to use. However, it lowers the utility of tuning some of the configuration knobs since much less RAM is available to be allocated to other important PostgreSQL functions. <br />
* **TPC-C** — TPC-C benefits from DBtune tuning but the throughput degrades over time which means that it doesn't follow the properties of a suitable benchmark as described above.<br />
* **Smallbank** — Similar behavior as TPC-C.<br />
* **TPC-H** — TPC-H is suitable to be tuned for query runtime. It takes 20 hours to load to 40 GB on an m5d.xlarge instance.<br />
* **TATP** — Too simple.<br />
* **Hyadapt** — Not consistent enough. There is no documentation available. <br />
* **Wikipedia** — Too simple. Some headroom is available when tuned for query runtime.<br />
* **YCSB** — Too simple.<br />
* **SEATS** — Degrades rapidly over time.<br />
* **AuctionMark** — Crashes during the loading phase. It has many inserts and so probably makes the database grow in size very quickly. The throughput quickly degrades over time.<br />
* **Voter** — Too simple, only has one query type. The database size can’t be increased.<br />
* **SIbench** — Too simple, only has two query types. The database size can’t be increased.<br />
* **NoOp** — Too simple, only has one query type. <br />
* **OTMetrics** — Too simple, only has one query type. <br />
* **TPC-DS** — No config file provided in BenchBase.<br />

If you try one of these benchmarks, you need to configure the following benchmark parameters: <br />
* **scalefactor**: Sets the size of the database. <br />
* **terminals**: Sets the number of threads querying the database. 
* **time**: Set this to a number of seconds that will cover the entire tuning duration.
* **rate**: Set this to unlimited to enable a bottleneck.
* **weights** [optional]: Configuring the weights decides the frequency of the different query types. 
For example if you run Twitter, you can set scalefactor to 8500 (which creates a 40 GB database), terminals to 400, time to 86400 (which is equivalent to one day), rate to unlimited and keep the weights as is.
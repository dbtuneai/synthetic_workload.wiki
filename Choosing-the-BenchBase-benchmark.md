### Background on synthetic versus real-world benchmarks
The DBtune service helps to identify bottlenecks of PostgreSQL database instances. In order for  DBtune to improve throughput or query runtime, the workload that is being tuned needs to have some form of bottleneck. This bottleneck is often related to the memory or disk, which can be resolved through a more careful configuration of the database instance. As a consequence, the benchmarks used in this guide should have the following properties:
* Mimic real-world workloads:
  *  Not too simple.
  *  Complex queries.
  *  Not too many writes that make the DB grow in size very quickly — This is unrealistic in real-world workloads.
* Manifest a bottleneck: 
  * The database size is significantly larger than available RAM memory.
  * Have enough threads — Terminals in _TPC-C_ terminology.
* Have a noisy but roughly constant performance trend:
  * The workload stays the same or with minor changes during the tuning. This is the case in real-world workloads which are for example day-time workloads or night-time workloads, where the workload is expected to stay roughly unchanged during those time windows, e.g., day, night.
The _ResourceStresser_, _Epinions_, and _CH-benCHmark_ benchmarks all follow these guidelines. However, we recommend using the _resourcestresser_ benchmark because it is faster to load. 

### Edit the BenchBase config file
Each benchmark in [BenchBase](https://github.com/cmu-db/benchbase) comes with a benchmark configuration file, which allows the user to change the database and its workload. 
Advanced users of this repo, can edit the BenchBase config file for the benchmark they want to use: <br />
`nano benchbase-postgres/config/postgres/sample_{benchmark}_config.xml`

This repo comes pre-configured with the config files for the _ResourceStresser_, _Epinions_, and _CH-benCHmark_ benchmarks. However, if you are using a different cloud instance than the one recommended, i.e., _m5d.xlarge_ for AWS EC2 and _Standard_D4s_v3_ for Azure VM, you must configure the parameter _scalefactor_ accordingly so that the database is significantly larger (e.g., at least 2 times larger) than the available RAM memory — This is important to produce a more realistic database. By using the config files provided with this repo, you will generate a 40 or 80 GB database (80 GB for _epinions_), which will work well with _m5d.xlarge_. The total database size scales linearly with _scalefactor_. <br /><br />

### On the BenchBase benchmarks
We recommend using one of the three pre-configured settings included in this repo for the _ResourceStresser_, _Epinions_, and _CH-benCHmark_ benchmarks. When running on an EC2 _m5d.xlarge_ instance no change is required. If you are running on Azure _Standard_D4s_v3_ with the P15 tier attached disk no benchmark configuration changes are needed for _ResourceStresser_ but we didn't explore the other benchmarks enough to make a firm recommendation.  

1. **ResourceStresser:** _scalefactor_ 80,000, _terminals_ 50, _weights_ [0,0,50,50,0,0]. These settings make this benchmark I/O heavy. It loads in 30 minutes. We recommend letting it run for one hour so that the TPS stabilizes, before starting the tuning session. The database size is initially 40 GB. This benchmark is used to stress either CPU, I/O or lock contention, depending on how you configure the weights.
2. **Epinions:** _scalefactor_ 10,000, _terminals_ 50. This benchmark takes ~26 hours to load — The database size here is 80 GB. This benchmark models an old social network platform and consists of nine different query types.
3. **CH-benCHmark:** _calefactor_ 400, _terminals_ 50. Note that this benchmark degrades slightly over time, meaning that the throughput is not stable. This benchmark takes ~80 minutes to load — The database size is 40 GB. This benchmark is a composite benchmark and consists of the _TPC-C_ workload and the _TPC-H_ workload running in parallel on the same tables.


All other benchmarks implemented in BenchBase have some issues that make them less suitable to use for tuning configuration knobs. The following is an analysis of the rest of the BenchBase benchmarks and their limitations: 

* **Twitter** — This benchmark will create a large number of locks which use up a lot of the RAM. DBtune will automatically predict a potential crash and change the configuration of the instance to avoid the machine crashing, so this benchmark is technically safe to use. However, it lowers the utility of tuning some of the configuration knobs since much less RAM is available to be allocated to other important PostgreSQL functions. <br />
* **TPC-C** — Benefits from DBtune tuning but the throughput degrades over time which means that it doesn't follow the properties of a suitable benchmark as described above.<br />
* **Smallbank** — Similar behavior as _TPC-C_.<br />
* **TPC-H** — Suitable to be tuned for query runtime. It takes 20 hours to load to 40 GB on an _m5d.xlarge_ instance.<br />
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
For example if you run _Twitter_, you can set _scalefactor_ to 8500 (which creates a 40 GB database), _terminals_ to 400, time to 86400 (which is equivalent to one day), rate to unlimited and keep the weights as is.
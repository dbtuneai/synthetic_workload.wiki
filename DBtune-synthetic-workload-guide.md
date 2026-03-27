We walk you through how to tune the configuration of PostgreSQL in one of the synthetic benchmarks of [BenchBase](https://github.com/cmu-db/benchbase) using [DBtune](http://www.dbtune.com/). This wiki describes what are the relevant available benchmarks that can be used for this task, how to set up a cloud instance and how to perform a full tuning session with [DBtune](http://www.dbtune.com/). The estimated time to set up a tuning session is 30 minutes. 

This wiki is separate from the DBtune [user guide](https://docs.dbtune.com/How%20to%20get%20started/). This wiki focuses on how to run an evaluation of DBtune using available synthetic benchmarks. If you have never used DBtune and you want to evaluate it on a synthetic benchmark, we recommend starting with this wiki. 

## Setting up a self-managed instance with BenchBase<br />
### Step 1: Create a cloud instance
Use Ubuntu 24.04 or Debian, since these are the operating systems we have setup scripts for. DBtune also supports other operating systems, see the DBtune [user guide](https://docs.dbtune.com/How%20to%20get%20started/) for more information. <br />

#### Azure VM
We suggest launching a _Standard_D4ads_v6_ instance with an added SSD on Microsoft Azure. Attach a disk by selecting the _Create and attach a new disk_ option with disk tier _P15_, which includes a storage type called _Premium SSD LRS_, size of 256 GB and Max IOPS 1100. 

#### AWS EC2
We suggest launching an _m5dn.2xlarge_ instance for this task.<br />


#### Other cloud providers
Cloud providers all differ to some extent but any instance which roughly corresponds in size, e.g., CPU, RAM, disk type and IOPS, with a different cloud provider should also work for the scope of this wiki.<br /><br />

### Step 2: Clone synthetic workload repo
SSH in your cloud instance and clone this repo — The repo supports instructions for both AWS EC2 and Azure VM.<br />

```javascript
git clone https://github.com/dbtuneai/synthetic_workload.git
```

### Step 3: Mounting the disk
Add the name of the disk you want the database on as an environment variable, so that the setup script can mount that disk to a folder.

#### Azure VM
Run the command: <br />
```javascript
lsblk
```

From the output check the name of the unmounted disk, i.e., nvme1n1 in this screenshot: <br />

<img src="https://raw.githubusercontent.com/dbtuneai/synthetic_workload/master/new-img.png" width="650">

<br />
Then run the command: <br />
Run the command: <br />
```javascript
export VAR=nvme1n1
```

#### AWS EC2
On a type-d instance, such as _m5dn.2xlarge_, the disk name will be _nvme1n1_, you can check with the command `lsblk`. Then run:<br />
```javascript
export VAR=nvme1n1
```

From the output check the name of the unmounted disk, i.e., nvme1n1 in this screenshot: <br />

<img src="https://raw.githubusercontent.com/dbtuneai/synthetic_workload/master/new-img.png" width="650">

<br />


Then run the command: <br />
```javascript
export VAR={name_of_disk}
```

### Step 4: Run the setup script
Run the setup script from the _synthetic_workload_ folder for your OS of choice by replacing the string _setup_ubuntu_24_ in the command below — The systems currently supported by this repo are `ubuntu` and `debian`: <br />
```bash
cd synthetic_workload
source setup_ubuntu_24.sh 
```

This script runs for about 6 minutes and automates the following steps:<br />
* Mount the specified disk to a directory.
* Install relevant packages for the benchmark.
* Install PostgreSQL 18 (binaries in `/usr/bin` and libraries in `/var/lib/postgresql/18/main`).
* Install the [BenchBase](https://github.com/cmu-db/benchbase) benchmarking suite.
* Move the loader and runner BenchBase scripts, and the pre-configured config files into the BenchBase folder called _benchbase-postgres_.
* Copy the PostgreSQL data directory to the mounted directory and set the PostgreSQL parameter data_directory accordingly.
* Set the PostgreSQL parameter _max_connections_.
* Create a PostgreSQL user.

You can check the PostgreSQL status using the commands `sudo service postgresql status` and validate using [this](https://github.com/dbtuneai/synthetic_workload/blob/master/logs/sudo_service_postgresql_status.txt) example file. Alternatively you can use `sudo systemctl status 'postgresql*'`. 
Additionally, you can analyze the PostgreSQL log located at `/var/log/postgresql/postgresql-18-main.log` and see an example log [here](https://github.com/dbtuneai/synthetic_workload/blob/master/logs/var_log_postgresql_postgresql-18-main.log).<br /><br />


### Step 5: Choice of benchmark
For this experiment, we are using different benchmarks based on the cloud environment:

- On Azure VM instances, we are using the *epinions* benchmark, which is pre-configured to run on the *Standard_D4ads_v6* instance type.

- On AWS EC2 instances, we are using the *resourcestresser* benchmark, which is pre-configured to run on the *m5dn.2xlarge* instance type.

Guidelines for choosing the benchmark settings and their downsides, as well as a description of all the available benchmarks in [BenchBase](https://github.com/cmu-db/benchbase) can be found in [this](https://github.com/dbtuneai/synthetic_workload/wiki/Choosing-the-BenchBase-benchmark) wiki.

For guidelines on how to use this repo with a different cloud instance can be found in [this](https://github.com/dbtuneai/synthetic_workload/wiki/Choosing-the-BenchBase-benchmark) wiki.  <br /><br />

### Step 6: Load synthetic data from BenchBase
Getting the database workload using [BenchBase](https://github.com/cmu-db/benchbase) ready to be used is time consuming. This is because we need to load the data first (~30 minutes for _resourcestresser_) and then warmup the workload for a while so that the workload reaches the steady state (~90 minutes for _resourcestresser_). This is what we call _Option 1_ below. While this process takes in total ~2 hours for _resourcestresser_ it is even longer for other benchmarks. 

To speed up the process, we have created a snapshot of the resourcestresser benchmark and stored it on S3. It takes ~10 minutes to download this snapshot, compared to ~2 hours for _Option 1_. If you are using an EC2 instance provided by DBtune, you can use this snapshot directly by following _Option 2_ below.

#### Option 1 — Slower option
This option is available for both AWS and Azure. 

Run the following command from the _benchbase-postgres_ folder, which was created when you ran the _setup.sh_ script. On EC2 _m5dn.2xlarge_ with our pre-configured settings _resourcestresser_ takes ~30 minutes to load — You can check that the loading is being performed correctly by checking your output with [this](https://github.com/dbtuneai/synthetic_workload/blob/master/logs/python_loader.py_--benchmark_resourcestresser.png) log. On Azure VM these approximate loading times will depend on the type of attached disk.<br />
```javascript
cd benchbase-postgres
python3 loader.py --benchmark resourcestresser
```

Replace _resourcestresser_ with `epinions` or `chbenchmark`, if you wish to run another benchmark. _epinions_ and _chbenchmark_ take ~12 hours  and ~80 minutes to load, respectively. <br />

#### Option 2 — Faster option, using cloud instances provided by DBtune
Getting the database workload using [BenchBase](https://github.com/cmu-db/benchbase) ready to be used is time consuming. This is because we need to load the data first and then warm up the workload for a while so that it reaches a steady state. To speed up the process, we have created snapshots of benchmarks and stored them in cloud storage. Using these snapshots takes ~10 mins to download compared to ~2 hours for option 1.

For Azure VM instances:
We've created a snapshot of the epinions benchmark (~720 minutes to load, ~120 minutes to reach steady state). If you are using an Azure VM instance provided by DBtune, run these commands to copy the snapshot from Azure blob storage to your VM instance:<br />

```javascript
sudo service postgresql stop
sudo -E azcopy login --service-principal --application-id $AZCOPY_SPA_CLIENT_ID --tenant-id $AZCOPY_SPA_TENANT_ID
sudo azcopy copy "https://benchmarksnapshots.blob.core.windows.net/snapshots/epinions/pg18/postgresql/*" /mnt/data/postgresql/ --recursive 
sudo chmod -R 750 /mnt/data/postgresql
sudo chown -R postgres:postgres /mnt/data/postgresql
sudo service postgresql start
```

For AWS EC2 instances:
We've created a snapshot of the *resourcestresser* benchmark (~30 minutes to load, ~90 minutes to reach steady state). If you are using an EC2 instance provided by DBtune, run these commands to copy the snapshot from S3 to your EC2 instance:<br />
```javascript
sudo service postgresql stop
sudo aws s3 cp s3://benchmarks-sql-dump/resourcestresser/pg18/postgresql/ /mnt/data/postgresql/ --recursive
sudo chmod -R 750 /mnt/data/postgresql
sudo chown -R postgres:postgres /mnt/data/postgresql
sudo service postgresql start
```

### Step 7: Terminal multiplexer
Use terminal multiplexer _screen_ for data loading and running the workload by running the command below — It will be useful if you want to disconnect while the benchmark is running and the tuning is being performed. 
```bash
screen
```

These are helpful terminal multiplexer commands.<br />
List all the screens: `screen -ls`<br />
Attach the screen: `screen -r {id}`<br />
Detach the screen: `ctrl-a + ctrl-d`<br /><br />

### Step 8: Run the synthetic workload 
Run the _runner.py_ command from the _benchbase-postgres_ folder to run the appropriate benchmark for your cloud provider:

For Azure VM instances (epinions benchmark):
```javascript
cd benchbase-postgres
python3 runner.py --benchmark epinions
```
You can check that the script is running correctly by checking your output with [this](https://github.com/dbtuneai/synthetic_workload/blob/master/logs/python_runner.py_--benchmark_epinions.txt) log. <br />


For AWS EC2 instances (resourcestresser benchmark):
```javascript
cd benchbase-postgres
python3 runner.py --benchmark resourcestresser
```
You can check that the script is running correctly by checking your output with [this](https://github.com/dbtuneai/synthetic_workload/blob/master/logs/python_runner.py_--benchmark_resourcestresser.txt) log. <br />


### Step 9: Detach the terminal
Detach the terminal after starting the workload by pressing: <br />
`Ctrl-a + Ctrl-d`<br /><br />

### Step 10: Workload warmup
This warmup period is only needed for the synthetic nature of the [BenchBase](https://github.com/cmu-db/benchbase) workload — Real-world workloads don't need this warmup period.

#### Option 1 above
Let it run for 90 minutes if you are running _resourcestresser_. 

#### Option 2 above
No further action needed.   <br /><br />

### Last step: 
Now that your cloud instance is prepared and the PostgreSQL database instance is up and running with your chosen [BenchBase](https://github.com/cmu-db/benchbase) workload, you're ready to begin a tuning session with DBtune.

To start, please consult the DBtune [user guide](https://docs.dbtune.com/How%20to%20get%20started) for comprehensive instructions on initiating a tuning session.

In step 3, point 4, you’ll need to modify the YAML configuration file. Ensure to enter the connection string as follows:
```javascript
  postgresql://admin:password@localhost:5432/benchbase
```
The “connection_url” should correctly reference the benchbase database as specified in the earlier setup.
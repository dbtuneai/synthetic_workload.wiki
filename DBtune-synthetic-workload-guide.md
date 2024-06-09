We walk you through how to tune the configuration of PostgreSQL in one of the synthetic benchmarks of [BenchBase](https://github.com/cmu-db/benchbase) using [DBtune](http://www.dbtune.com/). This wiki describes what are the relevant available benchmarks that can be used for this task, how to set up a cloud instance and how to perform a full tuning session with [DBtune](http://www.dbtune.com/). The estimated time to set up a tuning session is 30 minutes. 

This wiki is separate from the DBtune [user guide](https://app.dbtune.com/DBtune_userguide_PostgreSQL.pdf). This wiki focuses on how to run an evaluation of DBtune using available synthetic benchmarks. If you have never used DBtune and you want to evaluate it on a synthetic benchmark, we recommend starting with this wiki. 

## Setting up a self-managed instance with BenchBase<br />
### Step 1: Create a cloud instance
Use Ubuntu 20.04 or Debian, since these are the operating systems we have setup scripts for. DBtune also supports other operating systems, see the DBtune [user guide](https://app.dbtune.com/DBtune_userguide_PostgreSQL.pdf) for more information. <br />
#### AWS EC2
We suggest launching an _m5d.xlarge_ instance for this task.<br />

#### Azure VM
We suggest launching a _Standard_D4s_v3_ instance with an added SSD on Microsoft Azure. Attach a disk by selecting the _Create and attach a new disk_ option with disk tier _P15_, which includes a storage type called _Premium SSD LRS_, size of 256 GB and Max IOPS 1100. 

#### Other cloud providers
Cloud providers all differ to some extent but any instance which roughly corresponds in size, e.g., CPU, RAM, disk type and IOPS, with a different cloud provider should also work for the scope of this wiki.<br /><br />

### Step 2: Clone synthetic workload repo
SSH in your cloud instance and clone this repo — The repo supports instructions for both AWS EC2 and Azure VM.<br />

```javascript
git clone https://github.com/dbtuneai/synthetic_workload.git
```

### Step 3: Mounting the disk
Add the name of the disk you want the database on as an environment variable, so that the setup script can mount that disk to a folder.

#### AWS EC2
On a type-d instance, such as _m5d.xlarge_, the disk name will be _nvme1n1_, you can check with the command `lsblk`. Then run:<br />
```javascript
export VAR=nvme1n1
```

#### Azure VM
Run the command: <br />
```javascript
lsblk -o NAME,HCTL,SIZE,MOUNTPOINT | grep -i "sd"
```
From the output check the name of the unmounted disk, i.e., sdc in this screenshot: <br />
![sdc](https://github.com/dbtuneai/synthetic_workload/blob/master/img.png)
<br />
Then run the command: <br />
```javascript
export VAR={name_of_disk}
```

### Step 4: Run the setup script
Run the setup script from the _synthetic_workload_ folder for your OS of choice by replacing the string _setup_ubuntu_20_ in the command below — The systems currently supported by this repo are `ubuntu` and `debian`: <br />
```bash
cd synthetic_workload
source setup_ubuntu_20.sh 
```

This script runs for about 6 minutes and automates the following steps:<br />
* Mount the specified disk to a directory.
* Install relevant packages for the benchmark.
* Install PostgreSQL 14 (binaries in `/usr/bin` and libraries in `/var/lib/postgresql/14/main`).
* Install the [BenchBase](https://github.com/cmu-db/benchbase) benchmarking suite.
* Move the loader and runner BenchBase scripts, and the pre-configured config files into the BenchBase folder called _benchbase-postgres_.
* Copy the PostgreSQL data directory to the mounted directory and set the PostgreSQL parameter data_directory accordingly.
* Set the PostgreSQL parameter _max_connections_.
* Create a PostgreSQL user.

You can check the PostgreSQL status using the commands `sudo service postgresql status` and validate using [this](https://github.com/dbtuneai/synthetic_workload/blob/master/logs/sudo_service_postgresql_status.txt) example file. Alternatively you can use `sudo systemctl status 'postgresql*`. 
Additionally, you can analyze the PostgreSQL log located at `/var/log/postgresql/postgresql-14-main.log` and see an example log [here](https://github.com/dbtuneai/synthetic_workload/blob/master/logs/var_log_postgresql_postgresql-14-main.log).<br /><br />

### Step 5: Terminal multiplexer
Use terminal multiplexer _screen_ for data loading and running the workload by running the command below — It will be useful if you want to disconnect while the benchmark is running and the tuning is being performed. 
```bash
screen
```

These are helpful terminal multiplexer commands.<br />
List all the screens: `screen -ls`<br />
Attach the screen: `screen -r {id}`<br />
Detach the screen: `ctrl-a + ctrl-d`<br /><br />

### Step 6: Choice of benchmark
We will be using the _resourcestresser_ benchmark. Guidelines for choosing the benchmark settings and their downsides, as well as a description of all the available benchmarks in [BenchBase](https://github.com/cmu-db/benchbase) can be found in [this](https://github.com/dbtuneai/synthetic_workload/wiki/Choosing-the-BenchBase-benchmark) wiki. 

_resourcestresser_ in this repo comes pre-configured to run on the cloud instance recommended, i.e., _m5d.xlarge_ for AWS EC2 and _Standard_D4s_v3_ for Azure VM. For guidelines on how to use this repo with a different cloud instance can be found in [this](https://github.com/dbtuneai/synthetic_workload/wiki/Choosing-the-BenchBase-benchmark) wiki.  <br /><br />

### Step 7: Load synthetic data from BenchBase
Getting the database workload using [BenchBase](https://github.com/cmu-db/benchbase) ready to be used is time consuming. This is because we need to load the data first (~30 minutes for _resourcestresser_) and then warmup the workload for a while so that the workload reaches the steady state (~90 minutes for _resourcestresser_). This is what we call _Option 1_ below. While this process takes in total ~2 hours for _resourcestresser_ it is even longer for other benchmarks. 

To speed up the process we have created a snapshot of the _resourcestresser_ benchmark and stored it on _S3_. It takes ~10 mins to download this snapshot compared to ~2 hours for option 1. We call this _Option 2_ below and while this option is slightly more laborious it is the option that we recommend.

#### Option 1 — Slower option
This option is available for both AWS and Azure. 

Run the following command from the _benchbase-postgres_ folder, which was created when you ran the _setup.sh_ script. On EC2 _m5d.xlarge_ with our pre-configured settings _resourcestresser_ takes ~30 minutes to load — You can check that the loading is being performed correctly by checking your output with [this](https://github.com/dbtuneai/synthetic_workload/blob/master/logs/python_loader.py_--benchmark_resourcestresser.png) log. On Azure VM these approximate loading times will depend on the type of attached disk.<br />
```javascript
cd benchbase-postgres
python3 loader.py --benchmark resourcestresser
```

Replace _resourcestresser_ with `epinions` or `chbenchmark`, if you wish to run another benchmark. _epinions_ and _chbenchmark_ take ~28 hours  and ~80 minutes to load, respectively. <br />

#### Option 2 — Faster option, but currently available only for AWS and _resourcestresser_
Getting the database workload using [BenchBase](https://github.com/cmu-db/benchbase) ready to be used is time consuming. This is because we need to load the data first (~30 minutes for _resourcestresser_ and then warmup the workload for a while so that the workload reaches the steady state (~90 minutes for _resourcestresser_). To speed up the process we have created a snapshot of the _resourcestresser_ benchmark and stored it on _S3_. It takes ~10 mins to download this snapshot compared to ~2 hours for option 1. In order to use the snapshot, follow the steps.
* Create an _S3_ access policy (check [this](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create-console.html) AWS guide if you want to learn how to create IAM access policies):<br />
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::benchmarks-sql-dump/*"
        },
        {
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::benchmarks-sql-dump"
        }
    ]
}
```

* Create an IAM user in your AWS account and attach the policy to grant _S3ListBucket_ and _S3GetObject_ permission to that user (check [this](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#:~:text=users%20(AWS%20API)-,Creating%20IAM%20users%20(console),-You%20can%20use) AWS guide to learn how to create IAM users). If you already have an IAM user you can also use an existing one.
* Create an _AWS Access key_ for the user created and save it for subsequent retrieval (check [this](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_CreateAccessKey:~:text=%7Baws%3Ausername%7D%22%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%5D%0A%7D-,Managing%20access%20keys%20(console),-You%20can%20use) AWS guide to learn how to create AWS access keys). Choose the _Command Line Interface (CLI)_ option when creating the _AWS Access key_. 
* Install _awscli_ on the EC2 instance using the command<br />
```javascript
sudo apt-get install awscli -y
```
* Configure _awscli_ on the EC2 instance by providing the _AWS Access key ID_ and _AWS Access key_ created in previous step using the command<br />
```javascript
sudo aws configure
```

Now you are ready to copy the snapshot from _S3_ to the EC2 instance — This copy will take about 10 minutes. Run the commands<br />
```javascript
sudo service postgresql stop
sudo aws s3 cp s3://benchmarks-sql-dump/resourcestresser/postgresql/ /mnt/data/postgresql/ --recursive
sudo chmod -R 750 /mnt/data/postgresql
sudo chown -R postgres:postgres /mnt/data/postgresql
sudo service postgresql start
```
#### Option 3 — Faster option, AWS EC2 instance provided by DBtune
Getting the database workload using [BenchBase](https://github.com/cmu-db/benchbase) ready to be used is time consuming. This is because we need to load the data first (~30 minutes for _resourcestresser_ and then warmup the workload for a while so that the workload reaches the steady state (~90 minutes for _resourcestresser_). To speed up the process we have created a snapshot of the _resourcestresser_ benchmark and stored it on _S3_. It takes ~10 mins to download this snapshot compared to ~2 hours for option 1. If you are using an EC2 instance provided by DBtune, you can use the snapshot by following the steps. These copy the snapshot from S3 to the EC2 instance — This copy will take about 10 minutes. Run the commands<br />
```javascript
sudo service postgresql stop
sudo aws s3 cp s3://benchmarks-sql-dump/resourcestresser/postgresql/ /mnt/data/postgresql/ --recursive
sudo chmod -R 750 /mnt/data/postgresql
sudo chown -R postgres:postgres /mnt/data/postgresql
sudo service postgresql start
```

### Step 8: Run the synthetic workload 
Run the _runner.py_ command from the _benchbase-postgres_ folder to run the _resourcestresser_ workload — 
You can check that the script is running correctly by checking your output with [this](https://github.com/dbtuneai/synthetic_workload/blob/master/logs/python_runner.py_--benchmark_resourcestresser.txt) log. <br />
```javascript
cd benchbase-postgres
python3 runner.py --benchmark resourcestresser
```

### Step 9: Detach the terminal
Detach the terminal after starting the workload by pressing: <br />
`Ctrl-a + Ctrl-d`<br /><br />

### Step 10: Workload warmup
This warmup period is only needed for the synthetic nature of the [BenchBase](https://github.com/cmu-db/benchbase) workload — Real-world workloads don't need this warmup period.

#### Option 1 above
Let it run for 90 minutes if you are running _resourcestresser_. 

#### Option 2 above
Let the benchmark run for at least 5 minutes before starting the tuning session so that the workload stabilizes. 

#### Option 3 above
No further action needed.   <br /><br />

### Last step: 
Now that your cloud instance is prepared and the PostgreSQL database instance is up and running with your chosen [BenchBase](https://github.com/cmu-db/benchbase) workload, you're ready to begin a tuning session with DBtune.

To start, please consult the DBtune [user guide](https://app.dbtune.com/DBtune_userguide_PostgreSQL.pdf) for comprehensive instructions on initiating a tuning session. You can directly navigate to the "How to get started" section for detailed guidance.

In step 4 of the "How to get started" section, you'll need to modify the YAML configuration file. Ensure to enter the connection string as follows:
```javascript
host=localhost port=5432 dbname=benchbase user=admin password=password
```
Note that the entry for "database_name" should reflect "benchbase", consistent with the configuration set up earlier.
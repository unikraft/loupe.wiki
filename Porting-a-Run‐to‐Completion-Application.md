In this tutorial we will port a very simple test for a run-to-completion application to Loupe.
Our target is the [Sysbench](https://github.com/akopytov/sysbench) benchmark.
We will configure it to perform a simple CPU stress test for a couple of seconds and then exit, and use Loupe to check what system calls are required for the proper completion of that test.

This tutorial assumes you are running a modern (post ~2022) x86-64 Ubuntu/Debian distribution either natively or in a VM.

## Downloading and Setting up Loupe

Start by [**installing Docker**](https://docs.docker.com/engine/install/ubuntu/).
After that you can optionally run the post-install step to be able to [run Docker as a non-root (sudo) user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user).

Next install the necessary Debian and pip packages:

```
sudo apt install python3 python3-pip build-essential
pip3 install --break-system-packages gitpython
```

Clone the Loupe repository, as well as the Loupe database which contains the results of all past runs (needed for every analysis):

```
git clone https://github.com/unikraft/loupe.git
git clone https://github.com/unikraft/loupedb.git
```

Finally, build the Loupe base Docker image:

```
cd loupe
make docker
```

## Writing the test file and Dockerfile

Porting an application to Loupe requires writing two files:

1. A **Dockerfile** instructing Loupe how to build Sysbench and how to launch the analysis.
2. A **test script** that will check the success/failure status of each iteration of the test.

### Writing the Dockerfile

Let's start with the Dockerfile.
This is what it should contain for our fio test, save it as e.g. `sysbench.dockerfile`, we'll detail each bit next:

```dockerfile
FROM loupe-base:latest

# We are going to build sysbench from source, install dependencies to build it
RUN apt update
RUN apt install -y build-essential git autoconf libtool pkg-config

# Clone sysbench's repo:
RUN git clone https://github.com/akopytov/sysbench.git

# Build sysbench
RUN cd sysbench && ./autogen.sh && ./configure --without-mysql && make -j

# sysbench is ready, we still need to copy the test script in the container
COPY dockerfile_data/sysbench-test.py /root/sysbench-test.py
RUN chmod a+x /root/sysbench-test.py

# And finally the invocation of Loupe within the container it will run in:
CMD /root/explore.py --output-csv -t /root/sysbench-test.py --timeout 30 \
		     -b /root/sysbench/src/sysbench --test-sequential --disable-static \
		     -- cpu run --time=2
```

The file contains the following bits.
First, each analysis Dockerfile should use the Loupe base image:

```dockerfile
FROM loupe-base:latest
```

Next, we are going to build Sysbench from source, so we need a few dependencies (Debian packages): git, a C toolchain, and various other build utilities:

```dockerfile
RUN apt update
RUN apt install -y build-essential git autoconf libtool pkg-config
```

Next we download the sources of Sysbench by cloning its GitHub repository, and build it:

```dockerfile
RUN git clone https://github.com/akopytov/sysbench.git
RUN cd sysbench && ./autogen.sh && ./configure --without-mysql && make -j
```

After Sysbench is built, we'll transfer the test script (that we still need to write, we'll do that soon), and give it executable rights:

```dockerfile
COPY dockerfile_data/sysbench-test.py /root/sysbench-test.py
RUN chmod a+x /root/sysbench-test.py
```

The last line of the Dockerfile is the invocation of Loupe to start the analysis:

```dockerfile
CMD /root/explore.py --output-csv -t /root/sysbench-test.py --timeout 30 \
		     -b /root/sysbench/src/sysbench --test-sequential --disable-static \
		     -- cpu run --time=2
```

It contains a few important things:

- `explore.py` is part of Loupe, it is the script starting the analysis.
- `--output-csv` denote the analysis output format.
- `-t /root/sysbench-test.py` is the test script.
- `--timeout 30` indicates that each run that takes more than 30 seconds should be stopped and considered as a failure.
- `-b /root/sysbench/src/sysbench` is the binary under analysis, here it's the `sysbench` binary.
- `--test-sequential` denotes a run-to-completion test.
- `--disable-static` instructs Loupe to disable the static analysis phase (which is currently unstable).
- `--` separates Loupe's main options from what comes next, describing how Sysbench should be invoked for each iteration of the test.
- `cpu run --time=2` are the command line parameters to pass to the benchmark invocation (which is `/root/sysbench/src/sysbench`) indicating it should run the `cpu` test for 2 seconds.

### Writing the Test Script

The goal of the test script is to check the success/failure of each iteration of the test.
This test script will be called automatically by Loupe after each iteration and will take as input what the iteration outputted, i.e. what the corresponding run of `fio` printed on the command line.
Parsing that content will allow us to determine if the test was successful.

When the Sysbench test that we described in the Dockerfile above runs successfully, it will print a bunch of numbers and among this something like that:

```shell
CPU speed:
    events per second:  6778.23
```

For each application/workload ported to Loupe we need to define **success conditions**, i.e. how to determine in the test script the success/failure of a run.
Here we will define the success condition as: the CPU speed printed (here `6778.23`) should be superior to zero.

> Note that for run-to-completion benchmarks Loupe will automatically qualify a run as failed without invoking the test script if 1) the timeout indicated in the Dockerfile is reached before the application under test (here `sysbench`) exits and/or 2) the application under test exits with a non-zero return code. Here we ask `sysbench` to run for 2 seconds so if its execution exceeds the 30 seconds we set as timeout, something is clearly wrong. A non-zero return code is also a standard way to indicate failures in Linux/Unix programs.

We will write the test script for Sysbench in Python, but in absolute any language/program can be used.
It contains the following, that you should write in the location we previously specified in `sysbench.dockerfile`, which is `dockerfile_data/sysbench-test.py`:

```python
#!/usr/bin/python3

import sys, re

regex=re.compile("events per second:\s+([0-9.]+)") # We'll use this regular expression to grab the CPU speed

output = ""
with open (sys.argv[1], "r") as f: # The first command line parameter points to a file
    output = f.read()              # that contains the output of the last test iteration

# If our regular expression matches, grab the CPU speed and check that it's > 0
match = re.search(regex, output)
if match:
    speed = float(match.groups()[0])
    if speed > 0:
        exit(0)        # CPU speed is positive, test suceeded

exit(1) # Couldn't match the CPU speed regex, or it's not positive, test failed

```

The test script grabs the output of one iteration of Sysbench and use a regular expression to search for the bandwidth reported.
If the regular expression matches, the test script checks that it is superior to zero.

**The return value of the test script determines the success/failure status of the run it is invoked upon:**

- If the test script returns 0, the run is considered a success: whatever system call was faked/stubbed during that run is considered fakeable/stubbable
- If the test script returns 1, the run is considered a failure: whatever system call was faked stubbed during that run is considered as non-fakeable/non-stubbable

## Launching the Analysis

At that stage we are ready to start the analysis.
This is done as follows:

```
./loupe generate -b -db ../loupedb -a "sysbench" -w "cpu2sec" -d ./sysbench.dockerfile
```

This command line invocation contains:

- `generate`: the feature of Loupe we want to use, it's the main one, starting the analysis.
- `-b loupedb`: the path to the Loupe database git repository
- `-a "sysbench"`: name of the application under test
- `-w "cpu2sec"`: name of the workload applied to the application under test, here we use something to denote a 2 seconds read workload
- `-d ./sysbench.dockerfile` the Dockerfile we previously wrote

The analysis should take around 5 minutes.
Once it finishes the results will be in the form of a CSV file in `loupedb/sysbench/benchmark-cpu2sec/<unique id>/data/dyn.csv`.

Next you can follow the guide on [how to port a client/server application to Loupe](Porting-a-Client-Server-Application).

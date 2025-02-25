In this tutorial we will port a very simple test for a run-to-completion application, `fio`, to Loupe.
`fio` is a storage benchmark.
We will configure it to perform IO read operations on the filesystem for a couple of seconds and then exit, and use Loupe to check what system calls are required for the proper completion of that test.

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

Finally, build the analysis tool and the Loupe base Docker image:

```
cd loupe
make
make docker
```

## Writing the test file and Dockerfile

Porting an application to Loupe requires writing two files:

1. A **Dockerfile** instructing Loupe how to build the application and how to launch the analysis.
2. A **test script** that will check the success/failure status of each iteration of the test.

### Writing the Dockerfile

Let's start with the Dockerfile.
This is what it should contain for our fio test, save it as e.g. `Dockerfile.fio`, we'll detail each bit next:

```dockerfile
FROM loupe-base:latest

# We are going to build fio from source, install dependencies to build it
RUN apt update
RUN apt install -y build-essential git

# Clone fio's repo:
RUN git clone https://github.com/axboe/fio.git

# Build fio
RUN cd fio && make -j

# fio is ready, we still need to copy the test script in the container
COPY dockerfile_data/fio-test.py /root/fio-test.py
RUN chmod a+x /root/fio-test.py

# And finally the invocation of Loupe within the container it will run in:
CMD /root/explore.py --output-csv -t /root/fio-test.py --timeout 30 \
		     -b /root/fio/fio --test-sequential --disable-static \
		     -- --name=test --size=4K --time_based --runtime=2s
```

The file contains the following bits.
First, each analysis Dockerfile should use the Loupe base image:

```dockerfile
FROM loupe-base:latest
```

Next, we are going to build `fio` from source, so we need a few dependencies (Debian packages): git, and a C toolchain:

```dockerfile
RUN apt update
RUN apt install -y build-essential git
```

Next we download the `fio` sources by cloning its GitHub repository, and build it:

```dockerfile
RUN git clone https://github.com/axboe/fio.git
RUN cd fio && make
```

After `fio` is built, we'll transfer the test script (that we still need to write, we'll do that soon), and give it executable rights:

```dockerfile
COPY dockerfile_data/fio-test.py /root/fio-test.py
RUN chmod a+x /root/fio-test.py
```

The last line of the Dockerfile is the invocation of Loupe to start the analysis:

```dockerfile
CMD /root/explore.py --output-csv -t /root/fio-test.py --timeout 30 \
		     -b /root/fio/fio --test-sequential --disable-static \
		     -- --name=test --size=4K --time_based --runtime=2s
```

It contains a few important things:

- `explore.py` is part of Loupe, it is the script starting the analysis.
- `--output-csv` denote the analysis output format.
- `-t /root/fio-test.py` is the test script.
- `--timeout 30` indicates that each run that takes more than 30 seconds should be stopped and considered as a failure.
- `-b /root/fio/fio` is the binary under analysis, here it's the `fio` binary.
- `--test-sequential` denotes a run-to-completion test.
- `--disable-static` instructs Loupe to disable the static analysis phase (which is currently unstable).
- `--` separates Loupe's main options from what comes next, describing how `fio` should be invoked for each iteration of the test.
- `--name=test --time_based --runtime=2s` are the command line parameters to pass to the benchmark invocation (which is `/root/fio/fio`) indicating it should run for 2 seconds.

### Writing the Test Script

The goal of the test script is to check the success/failure of each iteration of the test.
This test script will be called automatically by Loupe after each iteration and will take as input what the iteration outputted, i.e. what the corresponding run of `fio` printed on the command line.
Parsing that content will allow us to determine if the test was successful.

When the `fio` test that we described in the Dockerfile above runs successfully, it will print a bunch of numbers and among this something like that:

```shell
   READ: bw=3136MiB/s (3289MB/s), 3136MiB/s-3136MiB/s (3289MB/s-3289MB/s), io=6272MiB (6577MB), run=2000-2000msec
```

For each application/workload ported to Loupe we need to define **success conditions**, i.e. how to determine in the test script the success/failure of a run.
Here we will define the success condition as: the bandwidth printed (here `3136MiB/s`) should be superior to zero.

> Note that for run-to-completion benchmarks Loupe will automatically qualify a run as failed without invoking the test script if 1) the timeout indicated in the Dockerfile is reached before the application under test (here `fio`) exits and/or 2) the application under test exits with a non-zero return code. Here we ask `fio` to run for 2 seconds so if its execution exceeds the 30 seconds we set as timeout, something is clearly wrong. A non-zero return code is also a standard way to indicate failures in Linux/Unix programs.

We will write the test script for `fio` in Python, but in absolute any language/program can be used.
It contains the following, that you should write in the location we previously specified in `Dockerfile.fio`, which is `dockerfile_data/fio-test.py`:

```python
#!/usr/bin/python3

import sys, re

regex=re.compile("READ: bw=([0-9]+)") # We'll use this regular expression to grab the bandwidth

output = ""
with open (sys.argv[1], "r") as f: # The first command line parameter points to a file 
    output = f.read()              # that contains the output of the last test iteration

# If our regular expression matches, grab the bandwidth and check that it's > 0
match = re.search(regex, output)
if match:
    bandwidth = int(match.groups()[0])
    if bandwidth > 0:
        exit(0)        # Bandwith is positive, test suceeded

exit(1) # Couldn't match the bandwidth regex, or it's not positive, test failed
```

The test script grabs the output of one iteration of `fio` and use a regular expression to search for the bandwidth reported.
If the regular expression matches, the test script checks that it is superior to zero.

**The return value of the test script determines the success/failure status of the run it is invoked upon:**

- If the test script returns 0, the run is considered a success: whatever system call was faked/stubbed during that run is considered fakeable/stubbable
- If the test script returns 1, the run is considered a failure: whatever system call was faked stubbed during that run is considered as non-fakeable/non-stubbable

## Launching the Analysis

At that stage we are ready to start the analysis.
This is done as follows:

```
./loupe generate -b -db ../loupedb -a "fio" -w "2secread" -d ./Dockerfile.fio
```

This command line invocation contains:

- `generate`: the feature of Loupe we want to use, it's the main one, starting the analysis.
- `-b loupedb`: the path to the Loupe database git repository
- `-a "fio"`: name of the application under test
- `-w "2secread"`: name of the workload applied to the application under test, here we use something to denote a 2 seconds read workload
- `-d ./Dockerfile.fio` the Dockerfile we previously wrote

The analysis should take around 5 minutes.
Once it finishes the results will be in the form of a CSV file in `loupedb/fio/benchmark-2secread/<unique id>/data/dyn.csv`.

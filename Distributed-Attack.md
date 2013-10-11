Whenever your test can't be conducted due to Vegeta hitting machine limits such as open files, memory, CPU or network bandwidth, it's a good idea to use Vegeta in a distributed manner.

In a hypothetical scenario where the desired attack rate is 30k requests per second, let's assume we have 3 machines available to us in a data center, all of them quite idle and connected to different network switches.
First of all, we need to install vegeta on all of those machines.

```shell
$ for machine in "10.0.1.1 10.0.2.1 10.0.3.1"; do
    scp vegeta $machine:~/bin/vegeta &
  done
```

Make sure the open file descriptor and process limits are set to a high number for your user **on each machine**. Get and set these values with the following commands:

```shell
$ ulimit -n # file descriptors
$ ulimit -u # processes / threads
```

After this is done, we're ready to start the attack. All we need to do is to divide the intended rate by the number of machines, and use that number on each attack. I will use [pdsh](https://code.google.com/p/pdsh/) for the orchestration.

```shell
$ pdsh -b -w '10.0.1.1,10.0.2.1,10.0.3.1' \
    'echo "GET http://yourtarget/" | vegeta attack -rate=10000 -duration=10s > result.dat'
```

After the previous command finishes, we can gather the result files to use on our report.

```shell
$ for machine in "10.0.1.1 10.0.2.1 10.0.3.1"; do
    scp $machine:~/result.dat $machine.dat &
  done
```

The `report` subcommand accepts multiple result files in a comma separated list. It will read them all and sort them by timestamp before passing them to the report function.

```shell
$ vegeta report -input="10.0.1.1.dat,10.0.2.1.dat,10.0.3.1.dat"
Requests      [total]               300000
Latencies     [mean, 95, 99, max]   223.340085ms, 326.913687ms, 416.537743ms, 7.788103259s
Bytes In      [total, mean]         3714690, 3095.57
Bytes Out     [total, mean]         0, 0.00
Success       [ratio]               100.0%
Status Codes  [code:count]          200:300000
Error Set:
```
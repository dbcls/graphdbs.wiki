Install Linux Mint 20
```
$ os_info
Linux Mint 20
Linux 5.4.0-26-generic
Intel(R) Core(TM) i7-10750H CPU @ 2.60GHz, 12 MB cache
1 CPU, 6 core (12 threads)
32 GB RAM
```

```
1 device has a firmware upgrade available.
Run `fwupdmgr get-upgrades` for more information.
```

Install Virtuoso
```
$ a.install automake libtool gperf
$ ./configure --prefix=/opt/virtuoso/7.2.5.1

checking OpenSSL version... configure: error: OpenSSL version 0.9.8e or greater is required.
$ echo deb http://security.ubuntu.com/ubuntu bionic-security main | sudo tee -a /etc/apt/sources.list
$ a.update
$ a.install libssl1.0-dev
```

Benchmark
```
$ virt.load latest -f taxonomy_2019-05-01.ttl
############################################################
# Loading <http://localhost/taxonomy_2019-05-01>

# Input file: /home/chiba/work/taxonomy_2019-05-01.ttl
# ln -s /home/chiba/work/taxonomy_2019-05-01.ttl /opt/virtuoso/7.2.5.1/var/lib/virtuoso/db//load.tmp/virt.load.65198

0.000 135.562 0.654 sec (log_enable, load, checkpoint)
135.562 sec (2.3 min) for load

# Checkpoint
0.654 sec

29726221 (29.7 M) triples are loaded
13156882 (13.2 M) triples per min

137 sec (2.3 min) in total
```

```
############################################################
# Loading <http://localhost/taxonomy_2019-05-01>

# Input file: /home/chiba/work/taxonomy_2019-05-01.ttl
# ln -s /home/chiba/work/taxonomy_2019-05-01.ttl /opt/virtuoso/7.2.5.1/var/lib/virtuoso/db//load.tmp/virt.load.65198

0.000 135.562 0.654 sec (log_enable, load, checkpoint)
135.562 sec (2.3 min) for load

# Checkpoint
0.654 sec

29726221 (29.7 M) triples are loaded
13156882 (13.2 M) triples per min

137 sec (2.3 min) in total
```

```
$ virt.load latest -f taxonomy_2019-05-01.ttl
############################################################
# Loading <http://localhost/taxonomy_2019-05-01>

# Input file: /home/chiba/work/taxonomy_2019-05-01.ttl
# ln -s /home/chiba/work/taxonomy_2019-05-01.ttl /opt/virtuoso/7.2.5.1/var/lib/virtuoso/db//load.tmp/virt.load.70591

0.000 133.092 0.652 sec (log_enable, load, checkpoint)
133.092 sec (2.2 min) for load

# Checkpoint
0.652 sec

29726221 (29.7 M) triples are loaded
13401055 (13.4 M) triples per min

134 sec (2.2 min) in total
```
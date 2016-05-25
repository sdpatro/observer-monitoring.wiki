The remote sender is contained in the **remote.py** file.

It uses **psutil** to obtain all the monitoring data of the current system, the following snippet of code selects all the needed data and wraps it into an object.

```python
def get_stats(name, nic):
    .....
    with open('/proc/uptime', 'r') as f:
        uptime_seconds = float(f.readline().split()[0])

    stats = {'date': datetime.datetime.now().isoformat(), 'name': name,
             'cpu': psutil.cpu_percent(interval=None, percpu=True), 'cpu_count': psutil.cpu_count(),
             'cpu_ctx_switches': psutil.cpu_stats().ctx_switches, 'cpu_interrupts': psutil.cpu_stats().interrupts,
             'ram': psutil.virtual_memory().percent,
             'ram-available': psutil.virtual_memory().available, 'ram-used': psutil.virtual_memory().used,
             'swap': psutil.swap_memory().percent, 'swap-total': psutil.swap_memory().total,
             'swap-used': psutil.swap_memory().used, 'disk_io_read': psutil.disk_io_counters().read_bytes,
             'disk_io_write': psutil.disk_io_counters().write_bytes, 'disk_total': psutil.disk_usage('/').total,
             'disk_used': psutil.disk_usage('/').used,
             'uptime': uptime_seconds}
    .....
    else:
        stats['disk_read_rate'] = 0
    prev_read = stats['disk_io_read']

    if prev_read != -1:
        stats['disk_write_rate'] = stats['disk_io_write'] - prev_write
    else:
        stats['disk_write_rate'] = 0
    prev_write = stats['disk_io_write']
    return stats
```

The remote sender first opens a remote TCP connection to the specified server, the root server's TCP listener to be specific. Thus it requires:
* Destination IP
* Destination Port
* Remote name
* NIC to monitor

Make sure all the parameters are correct else it will throw an error.

```python
@gen.coroutine
def run_remote():
    print "Enter destination IP: "
    dest_IP = raw_input()
    print "Enter destination port: "
    dest_port = raw_input()
    dest_port = int(dest_port)
    print "Enter remote name: "
    remote_name = raw_input()
    print "Enter preferred NIC: "
    nic = raw_input()

   .....
````

Each time the remote.py is run on the remote sender is run, it first sends a metadata object containing the machine's name, IP adddress, RAM and other specifications.

```python
specs = {"machine": platform.platform(), "node": platform.node(), "architecture": [platform.architecture()[0],platform.architecture()[1]],
                 "system": platform.system(), "release": platform.release(), "version": platform.version(),
                 "name": remote_name, "memory": psutil.virtual_memory().total}
```

All the objects sent via the TCP connection are JSON encoded using **json.dumps** function.
Characters sent through the TCP stream are UTF-8 encoded.

```python
specs = json.dumps(specs)
        text = str(specs) + '\n'
        yield stream.write(text.encode('utf-8'))
        time.sleep(1)
        while True:
            stats = get_stats(remote_name, nic)
            stats = json.dumps(stats)
            text = str(stats) + '\n'
            yield stream.write(text.encode('utf-8'))
            print text
            time.sleep(1)
```

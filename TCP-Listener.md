The TCP Listener is the server listening for the streamed data from all remote senders. It listens on the port **8889**.

It is run by the **start_listener** method.

```python
def start_listener(port):
    server = TCPListener()
    server.listen(port)
    print "Observer TCP running at port " + port

    tornado.ioloop.IOLoop.current().start()
```

Every time a new machine connects to the TCP Listener, it prints the remote IP and prints all the received data on the console.

```python
class TCPListener(TCPServer):
    # A new remote machine connects here.
    @gen.coroutine
    def handle_stream(self, stream, address):
        ip, file_no = address
        db = get_db('127.0.0.1', 27017)
        print "New IP connected: " + ip
        while True:
            try:
                while True:
                    yield self.insert_data(stream, db, ip)
            except StreamClosedError:
                return
            break
    .....
```

Along with listening for the data, it also writes all the data into the machine's **live data collection**. When the live data collection gets full (120 records or two minutes' live data), it is 60 seconds worth of data is condensed into one minute in the **stat data collection**.

```python
def condense(stat_coll, live_coll):
    while live_coll.count() > 120:
        live_data = live_coll.find().limit(60)

        cpu_core_count = len(((live_data[0])['cpu']));
        cpu_clear = []

        for i in range(0, cpu_core_count):
            cpu_clear.append(0)

        stat = {'date': str(datetime.datetime.now().isoformat()), 'name': 'sample-name', 'cpu': cpu_clear, 'ram': 0,
                'disk_io_read': 0, 'disk_io_write': 0, 'packets_sent': [0, 0], 'packets_recv': [0, 0], 'bytes_recv': 0,
                'bytes_sent': 0, 'ul_rate': 0, 'dl_rate': 0, 'disk_read_rate': 0, 'disk_write_rate': 0, 'disk_total': 0,
       .....

        print "Condensing..."
        stat_coll.insert(stat)
        print str(stat)
```
Along with that, the listener also makes sure that the remote IP stays up-to-date with the remote name. It also updates the time at which the remote IP was last online.
 



## Code

Reads from stdout in a subprocess as it comes (stream, no locking).

Implements two approaches which work equally well on mac: 

0. `NonBlockingStreamReader` class from [here](http://eyalarubas.com/python-subproc-nonblock.html)
1. `fcntl` (from a StackOverflow post)

```python
"""
Example of how to read from std out of a subprocess
In this example, output does not happen until the subprocess is complete, which is not ideal.

Output:
    2018-06-09 18:46:27.349787 b'fast\n'
    2018-06-09 18:46:27.350098 b'fast still\n'
    2018-06-09 18:46:27.350143 b'back after 1 seconds\n'
    2018-06-09 18:46:27.350174 b'back again after 2 seconds\n'
    2018-06-09 18:46:27.350200 b'boom\n'
    2018-06-09 18:46:27.350223 b'boom\n'
    2018-06-09 18:46:27.350245 b'boom\n'
    2018-06-09 18:46:27.357803 that is all

"""
import subprocess
import os, time
from datetime import datetime

# need "-u" for sleep to work
# p = subprocess.Popen(['python', '/Users/ajb/Downloads/catan-spectator/main.py'], stdout=subprocess.PIPE, shell=False)
p = subprocess.Popen(['python', '-u', 'shell.py'], stdout=subprocess.PIPE, shell=False)


from threading import Thread
from queue import Queue, Empty


class NonBlockingStreamReader:
    """from http://eyalarubas.com/python-subproc-nonblock.html"""

    def __init__(self, stream):
        '''
        stream: the stream to read from.
                Usually a process' stdout or stderr.
        '''

        self._s = stream
        self._q = Queue()

        def _populateQueue(stream, queue):
            '''
            Collect lines from 'stream' and put them in 'quque'.
            '''

            while True:
                line = stream.readline()
                # print(str(line), 'hah')
                if line:
                    queue.put(line)
                else:
                    raise UnexpectedEndOfStream


        self._t = Thread(target = _populateQueue,
                args = (self._s, self._q))
        self._t.daemon = True
        self._t.start() #start collecting lines from the stream

    def readline(self, timeout = None):
        try:
            return self._q.get(block = timeout is not None,
                    timeout = timeout)
        except Empty:
            return None


class UnexpectedEndOfStream(Exception): pass


import fcntl

def non_block_read(output):
    fd = output.fileno()
    fl = fcntl.fcntl(fd, fcntl.F_GETFL)
    fcntl.fcntl(fd, fcntl.F_SETFL, fl | os.O_NONBLOCK)
    try:
        return output.readline()
    except:
        return ""


nbsr = NonBlockingStreamReader(p.stdout)  # nonblocking, nbsr

while True:
    # time.sleep(0.5)
    # output = p.stdout.readline()  # blocking
    # output = non_block_read(p.stdout)
    output = nbsr.readline(0.1)
    if not output:
        pass
    else:
        print(datetime.now(), output)
```
## Output

```
2018-06-10 14:42:23.624100 b'fast\n'
2018-06-10 14:42:23.624174 b'fast still\n'
2018-06-10 14:42:24.627390 b'back after 1 seconds\n'
2018-06-10 14:42:26.628536 b'back again after 2 seconds\n'
2018-06-10 14:42:26.628648 b'boom\n'
2018-06-10 14:42:26.628722 b'boom\n'
2018-06-10 14:42:26.628786 b'boom\n'
```

### `shell.py`

```python
import time

print('fast'); print('fast still')
time.sleep(1); print('back after 1 seconds')
time.sleep(2); print('back again after 2 seconds')
print('boom'); print('boom'); print('boom')
```
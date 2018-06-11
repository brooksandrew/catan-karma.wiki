Simplest way to run Tkinter (`catan-spectator`) as a GUI gathering data to pass to a flask app/API which a front-end page will use to summarize stats sounds like it will involve:

**Option 1:**
- Modify `catan-spectator` to write to sqlite3, or similar db.  We'll only need to persist this DB as long as the process is running.  However, two separate processes (tkinter and flask) cannot read from the same in `:memory:` database ([here][in_memory_db]), so it might have to be written to disk.  Numpy arrays (and other python data structures) can be read/written with some tweaks ([here][numpy_sqlite]).

- Create a flask app, similar to [this one](https://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask) from `abrooks/catan` that exposes the endpoints needed for the stats that will go into the stats visualization page.  This app will read from the shared db created for the duration of the game.

- The storage layer could be `sqlite`, `pytables`/`hdf5`, or insert [bytecode directly into sqlite].


### Resources

[Blog post: Non blocking reading from a subprocess output stream in Python](http://eyalarubas.com/python-subproc-nonblock.html)


### Stub 

```python
import requests
import subprocess
import threading
from flask import Flask


p = subprocess.Popen(['catan-spectator', '--use_stdout'], stdout=subprocess.PIPE, shell=False)
nbsr = NonBlockingStreamReader(p.stdout)  # from http://eyalarubas.com/python-subproc-nonblock.html

game = 'game'  # TODO: instantiate settlers game using data structures from https://github.com/brooksandrew/catan


def catan_spectator_listener():
    while True:
        output = nbsr.readline(0.1)
        if not output:
            pass  # no new instructions
        else:
            # pass catan-spectator instruction string along as text.  This will be processed in the
            requests.put('http://localhost:5000/api/catan-spectator/instruction_text', json={"mytext": flask.jsonify(output)})


# run the process
b = threading.Thread(name='catan_spectator_listener', target=catan_spectator_listener)
b.start()


# -----------------------------------
# FLASK APP (stub)
# -----------------------------------

app = Flask(__name__)


@app.route('/catan-spectator/instruction_text', methods=['PUT'])
def process_catan_spectator_instruction():
    # TODO: modify game state:  add_settlement, roll
    return 'some instruction'


@app.route('stats', method=['GET'])
def stats1():
    # TODO: calculate stats from game state
    return 1


@app.route('stats', method=['GET'])
def stats2():
    return 2


if __name__ == '__main__':
    app.run(debug=True)


```     



[in_memory_db]:https://www.google.com/search?q=access+in+memory+sqllite+multiple+proceses&oq=access+in+memory+sqllite+multiple+proceses&aqs=chrome..69i57.8185j0j7&sourceid=chrome&ie=UTF-8

[numpy_sqlite]: https://stackoverflow.com/questions/18621513/python-insert-numpy-array-into-sqlite3-database

[bytecode directly into sqlite]:https://acviana.github.io/numpy-arrays-and-sql.html
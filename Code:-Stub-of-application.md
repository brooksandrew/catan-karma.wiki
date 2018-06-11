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
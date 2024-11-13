# Install Chimera!

Chimera can be easily installed with just a few lines of code.

Currently, Chimera is not on PyPI, since this repo is relatively small, a bandaid solution was decided to have people import the single file Chimera code from the raw source.

To install with the exec command, import requests and run this code:

```
exec(requests.get("https://raw.githubusercontent.com/38c1/Chimera/refs/heads/main/chimera.py").text) ```
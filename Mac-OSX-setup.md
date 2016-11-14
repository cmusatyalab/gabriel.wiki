The only incompatibility is the get_ip() function in gabriel/common/network/util.py

Please modify get_ip to use [netifaces](https://pypi.python.org/pypi/netifaces/) when running on OSX.
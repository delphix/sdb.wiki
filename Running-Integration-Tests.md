```
# Install pip for your Python 3 (there are multiple ways - here is the quickest for Ubuntu)
$ sudo apt update; sudo apt install python3-pip

# Install pre-requisite Python 3 packages through pip
$ python3 -m pip install aws python-config pytest pytest-cov

# Download reference regression dump
$ aws s3 cp --no-sign-request s3://sdb-regression-dumps/dump-201912060006.tar.lzma .

# Unarchive it
$ tar -x --lzma -f dump-201912060006.tar.lzma

# Set it up within the repos directory
$ mv dump-data/* tests/integration/data; rmdir dump-data

# Run the tests in terminal mode
$ python3 -m pytest -v --cov sdb --cov-report term tests
```
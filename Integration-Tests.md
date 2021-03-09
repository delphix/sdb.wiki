To setup and run the integration tests do the following from the root of the repo:
```
# Install pip for your Python 3 (there are multiple ways - here is the quickest for Ubuntu)
$ sudo apt update; sudo apt install python3-pip

# Optionally - Update your pip installation
sudo python3 -m pip install -U pip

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

To regenerate regression output do the following from the root of the repo:
```
$ PYTHONPATH=$(pwd) python3 tests/integration/gen_regression_output.py
```
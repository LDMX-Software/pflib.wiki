There are two kinds of binary data files.
1. `*.raw`: written by internal pedestals, decoded with `econd-decoder`
2. `*.dat`: written by Rogue using Run Control, decoded with `rogue-decoder.py`

How you run these programs depends on which conda environment you are in.

## ldmx-env-base
You are using this environment to develop pflib, so I'm assuming you have a build of pflib somewhere.

Running the C++ program can be done from the `build`
```
./build/econd-decoder -h
```

Running the Python rogue decoder needs the `PYTHONPATH` to be updated.
```
PYTHONPATH=${PWD}/build ./app/rogue-decoder.py
```
(I'm open to ideas on how to simplify this.)

## ldmx-env
These executables are installed and so should be available in your PATH already.
```
econd-decoder -h
```
or 
```
rogue-decoder.py -h
```
# Objective

Develop a REST API for (a subset of) WRENCH, and a Python API on top of it.

# Current Status as of 09/16/2022

- There is a working toy implementation of the REST API in the `wrench-daemon` branch of the 
[wrench repository](https://github.com/wrench-project/wrench), 
- There is a working toy implementation of the Python API in 
[this repository](https://github.com/wrench-project/wrench-python-api)

**Downsides**:
  - The REST API is completely ad-hoc, and the `wrench-daemon` uses [httplib](https://github.com/yhirose/cpp-httplib), which is pretty low-level
  - The documentation is generated completely ad-hoc using a bunch of weird ad-hoc scripts




    - There is an implementation that works right now, with
      by-hand Python code that places add-hoc REST calls to the
      wrench-daemon C++ code, which then handles it
    - There is the above .son file, while specifis the API nicely, with
      the advantage that the doc is generated.
    - There is currently no connection between the son anjd the implementation


- Step 0:
    - Go to https://editor.swagger.io/
        - Erase sample text there
        - Copy wrench-openapi.json in there
            - Will be in YAML, which you want to modify/tweak
            - But later you can export in JSON "Convert and save as jSON"
        - Copy-and-past paths to create a new one



- Step 1: Investigate an (easier?) alternative to httplib
    - Look at CROW cpp https://github.com/CrowCpp/Crow
    - Play with it to understand how it works by doing a small standalone example
    - Goal: replace the use of httplib by CROW,
        - Replace a root that exists using CROW, and see if it works
    - Rationale: less work to create/add routes with CROW
        - Check wether it's worth it, and if not

- Step 2:
    - Update all routes in current implementation using CROW
        - comment out most of the code and do just one route, and do it
          incrementally
    - Check that everything works

- Step 3: Do a good Python/REST API
    - Start modifying:
        - routes based on JSON spec
        - python API

    - Evolve JSON spec as needed



PERHAPS FOR LATER:
    - There are tools to take in the JSON and generate the Python code of the clien API automatically (swagger.io)
        - Never tried it. Could be useful, but we need a top-level Pythong API anyway
        - Question: is this something to pursue/worth it?

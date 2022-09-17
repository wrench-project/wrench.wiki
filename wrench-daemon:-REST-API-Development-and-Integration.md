## Overall Aim

Develop a REST API for (a subset of) WRENCH, and a Python API on top of it.

---

## Current Status as of 09/16/2022

- There is a working toy implementation of the REST API in the **`wrench-daemon` branch** of the 
[wrench repository](https://github.com/wrench-project/wrench), 
- There is a working toy implementation of the Python API in 
[this repository](https://github.com/wrench-project/wrench-python-api)

**Downsides**:
  - The REST API is completely ad-hoc, and the `wrench-daemon` uses [httplib](https://github.com/yhirose/cpp-httplib), which is pretty low-level
  - The documentation is generated completely ad-hoc using a bunch of weird ad-hoc scripts
  
As expected, techniques exist for REST API generation/documentation, etc. As a first step, there is a `wrench-openapi.json` file in `tools/wrench/wrench-daemon/doc` that defines a good (but small) REST API for WRENCH using the OpenAPI format. To look at the documentation: 
  
  - Go to [https://editor.swagger.io/](https://editor.swagger.io/)
  - Erase the sample text there
  - Copy-and-Paste the content of file `wrench-openapi.json` in there
  - Annoyingly, the content will be displayed in YAML, not JSON
  - In there, you can modify/tweak anything you want
    - For instance, to create a new path, just copy-and-paste one and modify the copy
  - On the right, you see the beautiful generated documentation
  - You can export it back to JSON ("Convert and save as JSON")

Now, there is NO CONNECTION right now between the content of this JSON file and what's actually implemented. The JSON is a standard (and automatically documented) was of describing a REST API, and the REST API that is implemented is totally ad-hoc. That should change. 

---

## Project Objectives

Here are the project objectives, broadly speaking:

  1. Specify the REST API using the OpenAPI Format, and have the automatically-generated (by Swagger) documentation added to the WRENCH on-line documentation
  2. Implement the REST API clien/server side following the OpenAPI API specification
  3. Move away from `httplib` and instead use CrowCPP: [https://github.com/CrowCpp/Crow](https://github.com/CrowCpp/Crow)

1 and 2 are key. 3 is not technically necessary, but may be super-nice? 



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

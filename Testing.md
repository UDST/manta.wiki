## Testing

### Output files test suite (global)
This global test suite considers LivingCity as a black box, where inputs are given and outputs are validated.
Tests are divided in Shallow and Deep tests. Shallow tests are fast (a couple of minutes at most), while deep tests are more exhaustive and take longer. Shallow tests are executed for all simulated people while deep tests are executed for a small set of people given by `test_setup.deep_testing_people`.

Pytest ensures that each test runs automatically for all Setups given by the global variable `pytest.test_setups`.
In addition, it ensures its simulation runs before each test, if it was not run before.
This allows the user to run a specific test, i.e. `pytest -x -s tests/outputFilesTestSuite.py::test06_last_edge_of_trip_should_go_to_end_intersection`

In the context of each test, the variable `test_setup` has all input and output variables regarding its setup. Therefore, no additional reading from the disk is necessary, since all output files are already loaded in memory. Since these variables are shared between tests, they should not be modified in the scope of the tests, only read.

The tests implemented so far are focused on the validation of the routing and the simulation. They are:
- **Test 01:** Shallow test that checks if the output files have the same length.
- **Test 02:** Shallow test that checks if people with completed trips have an equal path length according to the GPU simulation and the CPU routing (`for all p in people, if p.active == 2 then p.path_length_cpu == p.path_length_gpu`).
- **Test 03:** Shallow test that checks that the last time simulated is equal for all unfinished trips, meaning they were all interrupted at the end of the simulation.
- **Test 04a:** Shallow test that checks if people with completed trips have an equal traveled distance written in their in the `people` file and in the `route` file.
- **Test 04b:** Deeper version of the previous test, with the difference that each distance taken from the `route` file is manually calculated by adding all the edges' length in the path.
- **Test 05:** Deep test that checks if the first edge of each person's route in the `route` file starts from that person's `init_intersection` in the `people` file.
- **Test 06:** Deep test that checks if the last edge of each person's route in the `route` file ends in that person's `end_intersection` in the `people` file.
- **Test 07:** Deep test that verifies that every edge written in a route in the `route` file is connected directy with the next edge in that route.
- **Test 08:** Shallow test that verifies if every initial edge index in the `indexPathInit` output file is different (there should never be any repeated initial indexes).
- **Test 09:** Shallow test that verifies if there are not too many repeated distance values (which could indicate a routing bug).

### OD demands test suite (global)
This test also considers the simulator as a black box, but it aims to verify the simulation output in a deeper analysis over fewer trips. This is done in the following way:
1. 10 edges are randomly selected from the `edges` input file.
2. For each of those edges, 10 people are initialized with their initial intersection and the begginig of the edge and end intersection at the end of that edge.
3. The rest of the trip data is randomly set and the simulation is run.
4. After running the simulation, the test verifies that both the `people` and `route` files are consistent with the randomly generated demands because, in the vast majority cases, the correct trip will be the randomly selected edge.

### Unit test suite
This test suite runs the simulation with the specific flag activated `RUN_UNIT_TESTS=true`. This causes the simulator to run three groups of tests, each one testing a specific unit of the code:
- `filterODByTimeRange` test suite.
  - **Test 01:** Checks if an exception is raised when the number of OD pairs do not match the number of departure times.
  - **Test 02:** Checks in an empty list of trips is returned when no trips match the stipulated bounds.
  - **Test 03:** Checks if the function filter the OD and departure times vector correctly, including the lower bound and excluding the upper bound.
- `routingWrapper` test suite.
  - **Test 01:** Checks if an exception is raised when the number of OD pairs do not match the number of departure times.
  - **Test 02:** Checks if all trips that depart earlier than the batch start time are discarded.
  - **Test 03:** Checks if all trips that depart later or at exactly the batch end time are discarded.
  - **Test 04:** Checks if the OD and departure times are filtered correctly, including the lower bound and excluding the upper bound.
  - **Test 05:** Checks if the routes are correct for trips that have no edges in their route (same init and end intersection).
  - **Test 06:** Checks if the routes are correct for trips that have 1 edge in their route (taken from the `edges` input file).
- `simulateInGPU` test suite.
  - **Test 01:** Checks if the simulation works for a given correct set of trips with no exceptions raised.
  - **Test 02:** Checks if the length of all edges is correctly set in the structure `EdgesData`, corroborated with the `edges` input file.

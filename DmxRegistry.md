The DmxRegistry class is used to perform functions on the DMX registries that the OL Plot file stores. Registries are stored as a top-level XML structure: `<dmx_registry universe="UNIVERSE_NAME" />` where `UNIVERSE_NAME` is a unique identifier for the registry. Sub-elements of the registry are channels of the form `<channel address="ADDRESS" />` where `ADDRESS` is the DMX address assigned to the channel. Channels then contain two further sub-elements, `<fixture_uuid />` and `<function />` which hold the plot-specific UUID of the fixture the channel controls and the function on the fixture.

When a DMX registry is loaded by the program, it is loaded as a Python dictionary, where the key is the DMX address and the content is a tuple with element 0 being the fixture UUID and element 1 the function.

## DmxRegistry Documentation

### `get(universe_id)`

The `get` function searches the file root for a DMX registry object with the universe name `universe_id`. If such a registry is found, it is returned. If there is no registry with the specified universe name, the function returns `False`.

### `find(universe_id, address)`

The `find` function searches the specified universe in the XML file for a channel with the address `address`. If this channel is found, it is returned, if not, the function returns `False`.

### `create()`

This creates an empty Python registry with 512 channels.

### `populate(registry, universe_id)`

Given the Python registry `registry`, this will search the XML document for `universe_id` and fill the Python registry with the contents of that universe.


### `save(registry, universe_id)`

This function takes a Python registry and fills the XML universe with name `universe_id` with the information within it. If the specified universe does not exist in the XML document, it will create a new universe with that name.

### `get_free_channels(registry)`

Returns a list of the free channels in `registry`.

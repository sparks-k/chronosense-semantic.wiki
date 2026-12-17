A small knowledge graph (text_kg.xml) built on the OWL-Time ontology is provided as an example. Owlready2 was used to generate this KG from a JSON object of example data (test_data.json). Both the KG and the JSON file can be found in the code/kg sub-directory. The generate_kg.py script is written to work with JSON objects consisting of key:value pairs of a string and an integer array, for example:

```json
{
    "Event One": [2024, 2025],
    "Event Two": [1812, 1901]
}
```

By default, running the generate_kg.py script will re-generate the example knowledge graph from test_data.json. To do so, run the following command:

```bash
python generate_kg.py
```

Users can generate their own KG from any JSON data that follows the key:value format outlined above, by specifying the file or filepath using the --data arg at runtime, for example:

```bash
python generate_kg.py --data yourfile.json
```

Note that for the knowledge graph to build correctly in Owlready2, event name strings will be stripped of whitespace. Non-stripped event names are used in the next step to generate prompts. By default, the event_names_test.json file stores this information alongside test_kg.xml for use when generating datasets. If you specify your own data for the KG, a corresponding JSON object will be generated for you of the format:

```json
{
    "Event Name": "EventName"
}
```

In summary, passing the example yourfile.json as the --data arg will output yourfile_kg.xml and yourfile_names.json (saved by default to the code/kg directory).
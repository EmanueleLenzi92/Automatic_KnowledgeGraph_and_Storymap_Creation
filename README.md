# Graph and Storymap Automatic Creation

This project automatically generates:

- HTML Storymaps
- intermediate JSON files
- OWL graph files

starting from narrative CSV files and entity annotations linked to Wikidata. The narratives are created within the MOuntain Valorisation through INterconnectedness and Green growth (MOVING) H2020 European project. 

## Main Contents

- `movingCSVstories/`
  Input CSV files, one narrative per file.

- `gemma2_9b_Keywords/`
  JSON files with the same names as the CSVs, containing extracted entities and Wikidata IDs.

- `Lau.csv`
  Support file used to match each narrative with geographic and territorial information.

- `main.php`
  Main script that reads the CSVs, enriches entities with Wikidata and OSM data, and creates the outputs.

- `Triplify/`
  Java component used to transform the generated JSON into OWL Knowledge graph. The Knowledge graph is modelled on the Narrative Ontology<https://dlnarratives.eu/ontology.html>

## Requirements

To run the project locally you need:

- Windows
- XAMPP with Apache
- PHP
- Java
- Internet connection

The script uses online services such as Wikidata and OSM/QLever.

## How It Works

1. A CSV is read from `movingCSVstories/`
2. The script matches it with its row in `Lau.csv`
3. Entities are read from the CSV
4. Additional data is fetched from Wikidata
5. Geographic polygons are retrieved when available
6. A Storymap is created
7. A JSON file is created for Triplify
8. An OWL file is generated through `Triplify.jar`

## Outputs

The script produces:

- HTML Storymap files
- JSON files
- OWL files

## Local Use

1. Put the project inside the XAMPP web directory
2. Start Apache from XAMPP
3. Make sure Java is available
4. Run the main.php script

## Notes

- If a CSV cannot be matched in `Lau.csv`, it will be skipped
- If Wikidata or OSM services are unavailable, enrichment may be incomplete
- Large batches may take time to process









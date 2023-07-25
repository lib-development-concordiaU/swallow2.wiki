The software is written mostly in PHP following the MCV model. Some javascript files can be found in the View folder for UX purposes. No backend frameworks are used. Bootstrap (3.4.0) is used for the front end, the inclusion is made using CDN (call located in ./main.php).

## Folder Structure
* **Controller**: Scripts performing the systems actions. Usually executed using an ajax call from the View 
* **Images**: UX icons, identification (logo-image.png and logo-menu-image.png) and background image (background.jpg)
* **Maps**: Metadata maps for batch importing in json format.
* **Model**: Data model classes that allow UX script to show data and controller scripts to modify it.
* **Service**: Custom scripts that provide access to the system are located here.
* **Uploads**: Some use cases call for space to store some digital assets associated with the metadata. The software created a new folder with the swallow internal ID as name where the digital asset will be upload. In addition, an Imports folder is there by default were record files are stored during the batch ingestion process.
* **View**: UX files with their corresponding javascript are located here. 
* **Components**: UX reusable components are located here. Each component has their own folder, with the template HTML and php class implementing the render methid of the abstract Component Class.
* **Widgets**: Stand alone applications to deal with specific metadata fields, usually for complex fields. Each widget has its own independent folder, with its own dependencies. 
* **Definitions**: Metadata Structure definitions are located here. Definitions, usually versions, each have its own folder with the version number or a name. A definition folder contains: 
     1. **Workflow.json**: Item level schema definition.
     2. **Classification**: Class level and taxonomy definitions. Contains at minimum a taxonomy.json file and at least one class definition file.
     3. **Vocabulary**: Series of json files with the controller vocabularies definitions. This folder can be empty.

***
## Database Diagram and Structure

In Swallow2 the metadata definition and the values are very clearly separated, hence, the system’s flexibility and adaptability.

The definitions consists in series of json files stored on the Definitions folder. These files describe each of the metadata fields: Name, cardinality, controlled vocabulary definition, help page and display element, for example, dropdown, short or long text input boxed.  We will explain these files in detail in the following sections. 

On the other hand, the values for those fields for each described item are stored on a database. Figure 1 shows the ERE diagram for the Swallow2 database. Is a very simple structure that uses the NoSQL capabilities of MySQL to store the metadata values as unstructured json documents. Some values were kept on the relational portion of the database for rapid indexing and filtering. The same rationale was applied to the class table. 

![ERE Diagram for the Swallow2 database](https://github.com/lib-development-concordiaU/swallow2/blob/main/documentation/images/swallow2-ERE.jpg)

***
## Model Classes (API)
All classes that interact with the database to provide CRUD functionality extend db.php with the aim to have a consistent way of querying and traversing the data throughout the system. This implementation provides a functionality similar to a Recordset .  Let us look at an example to illustrate the behavior: show all cataloguers on the system.

Code example:
```
$cataloguers = new Cataloguer($conn)   		// Create the object passing the database connection
$cataloguers->selectAll()  			// Retrieves all the records from the database
for($i = 0; $i < $cataloguers->total; $i++){  	 
    $cataloguers->go($i)			// iterate through the list updating the properties
    echo($cataloguers->name)
}
```
DB being an abstract class requires following methods to be implemented:
| **Methods** | **Inputs** | **Output** |
| --- | --- | --- |
| **update()** | | Updates the object properties with the current record values. Called after go(index) |
| **select(id)** | id | Retrieves the record for the given id |
| **selectAll()** | | Retrieves all the record |
| **save()** | | Updates the values on the database with the ones on memory |
| **delete()** | | Perform the appropriate checks and actions for clean deletion of records. |

### Cataloguer
Extends DB. Implements CRUD functionality on the cataloguers table.

| **Methods** | **Inputs** | **Output** |
| --- | --- | --- |
| **authenticate** | email, password | True if is a match, false otherwise |
| **selectFromEmail** | email | Updates the object with the cataloguer owning the input email. Empty object otherwise |
| **selectFromName** | name | Updates the object with the cataloguer owning the input name. Empty object otherwise |
| **selectTop** | limit | Select the top (limit) cataloguers with most items described |
| **getTotal** | | Total number of registered cataloguers |

### Clase

Extends DB. Implements CRUD functionality on the class table

| **Methods** | **Inputs** | **Output** |
| --- | --- | --- |
| **selectChildren** | parentID | Updates the object list with the children of the given ID |
| **selectByDefinition** | Schema definition, parentID | Updates the object list with |
| **getAncentry** | | Recursive function. Returns the ancestry for the current object. Called after select |
| **isAncentor** | classID | True if the given classID is an ancestor of the current object |
| **getMetadataArray** | | Returns a flat array with the metadata properties key-value pairs. |

### Item

Extends DB. Implements CRUD functionality on the Item Table.

The metadata structure that is stored as json on the database is parsed to an associative array for in-memory manipulation. There is a hard limit on how deep the metadata structure can be as defined in the definitions/workflow.json file. At most, it can be "two levels deep", that is why some of the functions accept a maximum of two path parameters. This limit is by design, to prevent over complication of metadata schemas.

| **Methods** | **Inputs** | **Output** |
| --- | --- | --- |
| **updateValue** | path,key,value | Updates the key-value pair on the given path in the in-memory metadata array. |
| **addElement** | path,keyValueArray | Add the key-value array on the given path to the the in-memory metadata array. |
| **addElementMultiple** | path, keyValueArray, path2, parentid | Adds a multiple element to the in-memory metadata array |
| **deleteElement** | path, id, path2, parentid | Deletes the element (everything under it ) from the metadata array |
| **getElement** | path | Retuns the portion of the metadata array corresponding to the path |
| **getValue** | path,key | Returns the value from [path][key] or NULL if the path or the key not defined. |
| **exists** | title, classID | Return the swallowID of the found item or false otherwise |
| **prepareJson** | json | Prepares a json string for storage on the database |
| **selectLatests** | limit | Selects the newest created item regardless of the schema. |
| **metadataQuery** | in\_query, cataloguer, class page, orderby, schema, page\_size | High-level abstraction that allows retrieving items based on different criteria. Including simple queries on the json metadata using boolean operators as well as filtering on the structured data. |
| **selectCataloguerID** | cataloguerID | Retrieves all items created by the given cataloguer |
| **selectClassID** | classID | Retieves all item for the given class |
| **duplicate** | | Duplicates the current item on the database. Return the new SwallowID of the new item |

### Map

Model class to deal with the import maps. Two formats are supported: CSV and JSON. The general idea is to create a full record based on the target schema and include values when they exist. To do this the function traverses the target schema to create each section and key-values pairs, when creating these, tries to retrieve a value from the source record using the mapping.

| **Methods** | **Inputs** | **Output** |
| --- | --- | --- |
| **load** | Path | Load the map defined in path into memory |
| **validateControlledVocabulary** | Path,value | True if the value is defined in the controlled vocabulary defined on path. False otherwise |
| **getSourceValueCSV** | Target Schema Key (string), source record (array) | Value of for the given key equivalent on the source record if present. Empty array if not. |
| **getSourceValueJSON** | Target Schema Key (string), source record (array) | Value of for the given key equivalent on the source record if present. Empty array if not. |
| **getSourceStepJSON** | Target schema step name (string),source record (array)
 | Value of for the given step name on the source record. Empty array if not present |
| **getSourceStepCSV** | Target Schema Step Name (string), source record (array | Value of for the given step name on the source record. Empty array if not present |
| **mapRecord** | Source Record (array), format (string) | Mapped record |

### Metadata

Abstraction layer to manage the json portion of the records more easily.

| **Methods** | **Inputs** | **Output** |
| --- | --- | --- |
| **getFields** |
 | Arrays of the fields as defined on the definitions files. Each element is defined as follows [name=\>value, type=value] |
| **getValue** | key | Get the value for the given key or an empty string. |
| **setValue** | key, value | Sets the key to given value |
| **getJson** | | Json encoded string of the values array |


### Permission

Extends DB. Implements CRUD functionality for the permission table.

| **Methods** | **Inputs** | **Output** |
| --- | --- | --- |
| **selectByCataloguer** | CataloguerID | Updates the objects list with all permissions associated with the given cataloguer |
| **add** | cataloguerID, classID, role | Creates a new permission on the DB. |
| **delete** | cataloguerID, classID | Removes the permission from the DB |
| **hasAccess** | cataloguerID, classID | True if the permission exists. False otherwise. |

### Taxonomy

Abstraction layer to help navigate the classification taxonomy tree defined in /Definitions/Classification/taxonomy.json

| **Methods** | **Inputs** | **Output** |
| --- | --- | --- |
| **load** | path | Loads and parses the taxonomy file to memory |
| **getChildren** | | Return a new taxonomy object with the children of the current element |
| **nextSibling** | | Moves the current element to the next sibling |

### Workflow

Abstraction layer to help navigate the /Definitions/Workflow.json and the associated controlled vocabulary files.

| **Methods** | **Inputs** | **Output** |
| --- | --- | --- |
| **load** | path | Loads and parses the workflow file to memory |
| **loadFromVersion** | Schema name | Constructs the correct path to load the workflow file and calls load |
| **getStep** | Step name | Returns the step with the given name with its fields. False other wise |
| **getFields** | Step name | Returns the fields for the given step name |
| **getLabel** | Step nameField nameField value | Retrieves the label value for the fields where the URI is stored Returns a Label String if succesful. False Otherwise. |
| **getURI** | Step nameField nameField value | Retrieves the uri value for the given field and labelReturns URI if succesful. False Otherwise. |
| **getVocabulary** | Field Name | Given a controlled vocabulary field name populates the vocabulary property.Returns True if succesful. False Otherwise. |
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
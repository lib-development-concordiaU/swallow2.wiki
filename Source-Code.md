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

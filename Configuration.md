Before using Swallow2 we need to configure the DB connection, SMTP server, and other things on the /Model/db.config.php file. Also is important to define at least one schema on the /Definitions folder.

## Database and other configurations

| **PARAMETER** | **VALUES** | **DESCRIPTION** |
| --- | --- | --- |
| **$ldapAunthentication** | True or False | Whether to use a LDAP server for authentication. If true, go to /Controller/ldap/ldapAuth.php and configure the rest of the parameters there |
| **$defaultSchema** | String | Name of the default Schema. Must be one the available schemas. |
| **$GLOBALS['availableSchemas']** | Array of Strings | Names of all available schemas. The names must match de folder names on /Definitions. Avoid blank spaces |
| **$GLOBALS['smtpServer']** | String | Address of the desired SMTP server to send email notifications |
| **Database Configuration** $username,$password,$host,$dbname | String | Connection parameters to connect with the MySQL database. |

## Schema definition

The bulk of the configuration occurs on the definitions folder. Here is where the underlying metadata schema is defined as well some display options. Swallow2 is capable of handling multiple schema simultaneously, thus allowing user to describe multiple object types inside the same installation. This feature is also useful for evolving schemas because it allows to easily deploy new schema versions quickly without the need of migrating the existing records. Old records will remain accessible and editable in their version.

The definitions files can be divided into two main types: classes and records

- **Classes** : Classes are used to define repeatable information, common to many records, and organized in a hierarchy. Let's look at an example to better understand: An organization owns many collections that are organized into series. Is undesirable to include this information into every single record. It would be preferable to have this information in a structure that reflects the hierarchy and prevents repeating the data across multiple records. To define these structures Swallow2 uses a taxonomy file (defining the hierarchy) and as many classes files as necessary (defining the data fields of each class).
- **Records:** Records are defined on the workflow file and the controlled vocabularies files. The workflow defines the structure of the metadata schema that's unique to each record, for example the title or the creation date. If the property values are governed by a controlled vocabulary, this should be defined in a vocabulary file and referenced from the workflow.

In figure 2 we can see how all these files are used by UX engine to generate the edit interfaces, filter facets and display the data correctly.

In the following sections, we will looking in more detail at each of the configuration files.

![](https://github.com/lib-development-concordiaU/swallow2/blob/main/documentation/images/definition-files.png)

**Figure 2 - Definition files diagram and data flow**

### Building a Workflow

#### The workflow file

| **Field Name** | Mandatory | Description |
|--- | --- | ---|
| **"schema\_version"** | \* | # The name of the schema |
| **"steps"** | \* | # For complex schemas Swallow2 allows the use of steps. Steps will be rendered as separated pages on the UX |
| steps->**"name"** | \* | # The name of the step |
| steps->**"type"** | \* | # Cardinality of the step: single or multiple |
| steps->**"help"** | | # URL of a help page for the step. |
| steps->**"fields":** | | # Array of data fields |
| steps->fields->**"name":** | \* | # label to be display on the UX and key used to store the value |
| steps->fields->**"Type":** | \* | # UX element to use to input/edit the values: shorttext, longtext, dropdown|vocabulary, lookup |
| steps->fields->**"Source":** | | # Path to the vocabulary file |
| steps->fields->**"help":** | | # URL of the help page for this field |
| steps->fields->**"multiple":** | | # yes if is a repeatable field |

Example: Item Description step of the Spoken Web Schema


```
{
        "name": "Item_Description",
        "type":"single",
        "help":"https://spokenweb-metadata-scheme.readthedocs.io/en/latest/5-metadata-fields.html#title",
        "fields":[
            {
                "name": "title",
                "type":"longtext"
            },
            {
                "name": "title source",
                "type":"shorttext"
            },
            {
                "name": "title note",
                "type":"longtext"
            },
            {
                "name": "language",
                "type":"dropdown|vocabulary",
                "source":"Vocabulary/Language.json”
            },
            {
                "name": "production context",
                "type":"dropdown|vocabulary",
                "source":"Vocabulary/ProductionContext.json”
            },
            {
                "name": "genre",
                "type":"dropdown|vocabulary",
                "source":"Vocabulary/Genre.json”
                "multiple":"yes"
            },
            {
                "name": "series title",
                "type":"shorttext"
            },
            {
                "name": "subseries title",
                "type":"shorttext"
            },
            {
                "name": "identifiers",
                "type":"shorttext",
                "multiple":"yes"
            }

        ]
    },

```

**Figure 3 - Example record editing screen**

![](https://github.com/lib-development-concordiaU/swallow2/blob/main/documentation/images/edit-item-screen.png)


#### Controlled vocabularies
| **Field Name** | Mandatory | Description |
| --- | --- | --- |
| **"values":** | \* | # Array of values |
| values->**"label",** | \* | # Display label to use. Value to stored |
| values->**"uri"** | | # URI pointing to the label concept. Used for linked data exports |

Example: Shortened version of the Spoken Web rights controlled vocabulary

```
{
    "values": [
      {
        "label": "The Public Domain Mark (PDM)",
        "uri": "https://creativecommons.org/publicdomain/mark/1.0/"
      },
      {
        "label": "No Copyright non commercial reuse only (NoCNC)",
        "uri": "http://rightsstatements.org/page/NoC-NC/1.0/?language=en"
      },
      {
        "label": "No Copyright Other Known Legal Restriction (NoC-OKLR)",
        "uri": "http://rightsstatements.org/page/NoC-OKLR/1.0/?language=en"
      },
      {
        "label": "In Copyright (InC)",
        "uri": "http://rightsstatements.org/vocab/InC/1.0/"
      },
      {
        "label": "In Copyright Educational Use Permitted (InC-EDU)",
        "uri": "http://rightsstatements.org/vocab/InC-EDU/1.0/"
      },
      {
        "label": "Copyright Not Evaluated (CNE)",
        "uri": "http://rightsstatements.org/vocab/CNE/1.0/"
      },
      {
        "label": "The Creative Commons CC0 1.0 Universal Public Domain Dedication (CC0)",
        "uri": "http://creativecommons.org/publicdomain/zero/1.0/"
      }
    ]
  }

```


### Taxonomy building and classes definition

#### Building a taxonomy

| **Field Name** | Mandatory | Description |
| --- | --- | --- |
| **"version"** | \* | # The name of the schema |
| **"hierarchy":** | \* | # Nested array defining the classes structute |
| hierarchy->**"label"** | \* | # class name |
| hierarchy->**"definition"** | \* | # path the metadata field definition file |
| hierarchy->**"sub\_classes":** | \* | # Array of sub classes (children classes) or if is a final class set to an empty array |

Example
```
"version":"1",
   "hierarchy":[
       {
           "label":"partner_institution",
           "definition":"partner_institution.json",
           "sub_classes":[
                {
                "label":"collection",
                "definition":"collection.json",
                "sub_classes":[
                    {
                        "label":"series",
                        "definition":"series.json",
                        "sub_classes":[]
                    }
                ]
                }
            ]
       }
   ] 
```


#### Defining the classes

| **Field Name** | Mandatory | Description |
| --- | --- | --- |
| " **name"** | \* | # The name of the class |
| " **version"** | \* | # schema version number |
| "**fields":** | \* | # Array of properties use to describe the class |
| fields->"**name"** | \* | # Field name |
| fields->"**type"** | \* | # shorttext or longtext |

Example

```
{
    "name":"collection",
    "version":"1",
    "fields":[
        {
            "name": "description",
            "type":"longtext"
         }
    ]
}
```

## Import Maps
Import Maps allow Swallow2 to batch ingest data from other sources such as third party systems, databases and spreadsheets. At the moment, it is possible to create maps or crosswalks for csv formatted data as well as JSON.

```
{
    "source file type": "JSON", # JSON or CSV file type
    "source schema": "Scuttle JSON file", # Source Schema name
    "target schema": "web\_element", # target schema. Must match the name # definition on the Workflo
    "fieldmap":[
     { # imported records must be assigned to an existing cataloguer
        "source_field":"author", # column or key name for the author
        "target_field":"Cataloguer.email", # Fixed value
        "type":"single" # Fixed value
     },
     { # imported records must be assigned to an existing class
        "source_field":"class", # column or key name for the class id
        "target_field":"Class.id", # Fixed value.
         "type":"single" # Fixed value
      },

      {
        "source_field":"field_name", # column or field name
        "target_field":"step_name/field_name",# Path and name on the target schema
        "type":"single" # Cardinality of the field single or multiple.
        },
     ]
}
```

Example
```
{
    "source file type": "JSON",
    "source schema": "Scuttle JSON file",
    "target schema": "web\_element",
    "fieldmap":[
        {
            "source_field":"author",
            "target_field":"Cataloguer.email",
            "type":"single"
        },
        {

            "source_field":"class",
            "target_field":"Class.id",
            "type":"single"
        },

        {
            "source_field":"title",
            "target_field":"Item_Description/title",
            "type":"single"
        },

        {
            "source_field":"description",
            "target_field":"Item_Description/description",
            "type":"single"
        },
        {
            "source_field":"link",
            "target_field":"Item_Description/link",
            "type":"single"
        },
        {
            "source_field":"categories",
            "target_field":"Item_Description/category",
            "type":"multiple"
        }
    ]
}
```



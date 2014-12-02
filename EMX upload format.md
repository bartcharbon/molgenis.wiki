## Introduction

Historically MOLGENIS has used OMX however some users found it to complicated. Therefore we now have a new 'EMX' (entity model extensible) format: a flexible spreadsheet format to model any tabular data set that can be uploaded directly using Excel or a zipfile containing tab-delimited *.txt files. The power comes from the meta data sections 'attributes' and 'entities' to define a custom data structure. 

This document describes how the format works based on an example: 

## Example data

For example, lets assume we want to upload the following data into MOLGENIS using either Excel (with sheets named 'cities', 'persons', 'users') or a zipped bundle of tab-delimited files (with files cities.txt, persons.txt, users.txt):


### Cities

| cityName   |
|------------|
| new york   |
| metropolis |

### Persons

| displayName | firstName | lastName | birthdate  | birthplace | children           |
|-------------|-----------|----------|------------|------------|--------------------|
| john doe    | john      | doe      | 1976-13-03 | new york   |                    |
| jane doe    | jane      | doe      |            | metropolis |                    |
| pape doe    | papa      | doe      |            | new york   | john doe, jane doe |

Notes: birthplace refers to elements in the cityName values in the cities table. children contains comma seperated values refering to other person instances via displayName (trailing spaces will be removed).


### Users


| userName | active | displayName | firstName | lastName | birthdate  | birthplace | children           |
|----------|--------|-------------|-----------|----------|------------|------------|--------------------|
| jdoe     | TRUE   | john doe    | john      | doe      | 1976-13-03 | new york   |                    |
| jdoe2    |        | jane doe    | jane      | doe      |            | metropolis |                    |
| pdoe     |        | papa doe    | papa      | doe      |            | new york   | john doe, jane doe |

Note: users looks exactly like person, except it has two columns more (userName, active).

## Meta data

Using the Meta Data capabilities you can define your data structures. This section is optional, e.g. because somebody else has already uploaded the meta data.

The core section is the 'attributes' sheet that describes the smallest atomic data elements of the data structure. Per attribute you can define name, type and a series of additional constraints. Attributes are grouped into 'entities' which can be thought of as data tables. When defining your own meta data the 'attributes' section is required.

Optionally, additional meta-data can be provided. The section on 'entities' enables the description and tagging of the data tables, although in more advanced models they can also be (object oriented) data classes, categorical/ontological value sets, or even more abstract entities. The section on 'packages' enables grouping of entities into '(sub)packages' which depending on the context can relate to organisation (e.g. EBI), standardization body (e.g. MIABIS), or data organisation (e.g. investigations, studies, assays). And finally, the section on 'tags' enables definition of simple text tags, ontology references up to full RDF triples.

### 'Attributes' sheet
The attributes sheet is used to define the data elements per data entity. The example below defines a simple data structure with entities 'city', 'person' and 'user'. Note that 'user' had exactly the same attributes as 'person' so we will use 'object orientation' to say that 'user' is a special kind of 'person'.

| entity  | attribute   | dataType | nillable | refEntity | idAttribute | description             |
|---------|-------------|----------|----------|-----------|-------------|-------------------------|
| cities  | cityName    |          |          |           | TRUE        |  unique city name       |
| persons | displayName |          |          |           | TRUE        |  unique name            |
| person  | firstName   |          |          |           |             |  first name             |
| persons | lastName    |          |          |           |             |  family name            |
| persons | birthdate   | date     | TRUE     |           |             |  day of birth           |
| persons | children    | mref     | TRUE     | person    |             |  parent-child relation  |
| persons | birthplace  | xref     | TRUE     | city      |             |  place of birth         |
| users   | username    |          |          |           | TRUE        |  unique login name      |
| users   | active      | bool     | TRUE     |           |             |  whether user is active |

### 'Attributes' options
Required columns:

* entity : name of the entity this attribute is part of
* attribute : name of attribute, unique per entity

Optional columns (can be omitted):

* dataType: defines the data type (default: string)
  * string : character string of <255 characters
  * text : character string of unlimited length (usually <2Gb)
  * int : natural numbers like -1, 0, 3. Optionally use rangeMin and rangeMax
  * long : non-decimal number of type long
  * decimal : decimal numbers like -1.3, 0.5, 3.75 (float precision)
  * bool : yes/no choice
  * date : date in yyyy-mm-dd format
  * datetime : date in yyyy-mm-dd hh:mm:ss
  * xref : cross reference to another entity; requires refEntity to be provided
  * mref : many-to-many relation to another entity; requires refEntity to be provided
  * compound : way to assemble complex entities from building blocks (will be shown as tree in user interface); requires refEntity to be provided
* refEntity : used in combination with xref, mref or compound. Should refer to an entity.
* nillable : whether the column may be left empty. Default: false
* idAttribute : whether this field is the unique key for the entity. Default: false
* description : free text documentation describing the attribute
* rangeMin : used to set range in case of int attributes
* rangeMax : used to set range in case of int attributes
* lookupAttribute : true/false to indicate that the attribute should appear in the xref/mref search dropdown in the dataexplorer
* label : optional human readable name of the attribute
* aggregateable : true/false to indicate if the user can use this atrribute in an aggregate query
* labelAttribute : true/false to indicate that the value of this attribute should be used as label for the entity (in the dataexplorer when used in xref/mref)
* readOnly true/false to indicate a readOnly attribute
* tags : ability to tag the data referring to the tags sections, described below

### 'Entities' sheet (optional)
In most cases the 'attributes' sheet is all you need. However, in some cases you may want to add more details on the 'entity' that the attributes are part of, or even use more advanced data modelling concepts such as 'abstract' (for interfaces) and 'extends' (for inheritance). Optionally, you can group your entities using 'packages'. For example:


| entity  | package | extends | abstract | description                                                       |
|---------|---------|---------|----------|-------------------------------------------------------------------|
| person  | people  |         | true     | person defines general attributes like firstName, lastName        |
| user    | people  | person  |          | users extends persons, meaning it 'inherits' attribute definition |
| patient | people  | person  |          | patient extends person, adding patientNumber                      |

### 'Entities' options
Required columns:

* entity : unique name of the entity. If packages are provided, name must be unique within a package.

Optional columns:

* extends : reference to another entity that is extended
* package : name of the group this entity is part of
* abstract : indicate if data can be provided for this entity (abstract entities are only used for data modeling purposes but cannot accept data)
* description : free text description of the entity
* tags : ability to tag the data referring to the tags sections, described below

### 'Packages' sheet
When data structures become larger, or when many data tables are loaded then the package mechanism enables to group your (meta)data. The packages sheet enables addition of meta-data describing the packages. For example:

| name   | description                                                   | parent | tags     |
|--------|---------------------------------------------------------------|--------|----------|
| root   | my main package                                               |        |          |
| people | sub package holding entities to describe all kinds of persons | root   | homepage |

### 'Packages' Options
Required columns:

* name : unique name of the package. If parent package is provided the name is unique within the parent.

Optional columns:
* description : free text description of the package
* parent : use when packages is a sub-package of another package
* tags : mechanism to add flexible meta data such as ontology references, hyperlinks

### 'Tags' sheet (BETA)
Optionally, additional information can be provided beyond the standard meta data described above. Therefore all meta-data elements can be tagged in simple or advanced ways (equivalent to using RDF triples). For example, above in the packages example there is a 'homepage' tag provided. For example:

| identifier | label                   | objectIRI               | relationLabel          | codeSystem | relationIRI |
|------------|-------------------------|-------------------------|------------------------|------------|-------------|
| like       | like                    |                         |                        |            |             |
| homepage   | http://www.molgenis.org | http://www.molgenis.org | homepage               |            |             |
| docs       | http://some.url         | http://www.molgenis.org | Documentation and Help | EDAM       | http://edamontology.org/topic_3061 |

### 'Tags' options

Required columns:
* identifier : unique name of this tag, such that it can be referenced
* label : the human readable label of the tag (e.g. the 'like' tag as shown above).

Optional columns:
* objectIRI: url to the value object (will become an hyperlink in the user interface)
* relationLabel: human readible label of the relation, e.g. 'Documentation and Help'
* relationIRI: url to the relation definition, e.g. http://edamontology.org/topic_3061
* codeSystem: name of the code system used, e.g. EDAM

## Wish list

Change or change documentation:

* 'required' and 'unique' (and xref_entity?) property for attribute?
* create separate 'unit' list?
* can we hload dataset without entity / attributes (auto load?)
* create 'category'
  * code, label, ismissing, description, ontology
  * use decorator to automatically produce identifier (optional)
* validation rules

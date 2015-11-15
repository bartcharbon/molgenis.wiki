** 
this contents will be moved to http://github.com/molgenis/molgenis.org 
**

### How to create a column of the 'file' data type v2015-07-28 (Example)

### You will need:
1. Meta data containing a column with this configuration:
    1. dataType --> "file"
    2. refEntity --> "FileMeta"
Example file: molgenis-app/src/test/resources/file_datatype-test.xlsx
2. The file you would like to upload.

### How to upload the file datatype EMX model metadata. 
Go to the importer and upload the example file: "molgenis-app/src/test/resources/file_datatype-test.xlsx".

### To upload a file:
1. Go to data-explorer
2. Select the "File" entity
3. Click on the + button to create a new entity.
4. Fill in the description 
5. Select a file 
6. Create new entity.

The file is now uploaded.
In the FileMeta entity you can find the metadata about the file.

### FAQ:
1.	It is also possible to upload a file via the Rest API.
2.	Only the user that has uploaded a file, can download it and see it.
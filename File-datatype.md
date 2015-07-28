### How to upload a File into Molgenis v2015-07-28

### You will need:
1. Meta data with a column with data type (dataType) "file" en refEntity FileMeta. Examplr: molgenis-app/src/test/resources/file_datatype-test.xlsx
2. The file to upload.

Check that you have the File entity in the data explorer. If not then follow the next steps.

### How to upload the filetype EMX model metadata. 
Upload this file: “molgenis-app/src/test/resources/file_datatype-test.xlsx”. After the file will be uploaded you can find the “File” entity your data explorer.

### To upload a file:
1. Go to data-explorer
2. Select the File entity
3. Click on the + button to create a new entity.
4. Fill in the description 
5. Select a file 
6. Create new entity.

The file is now uploaded.
In the FileMeta entity you can find the metadata about the file.

### FAQ:
1.	It is also possible to upload a file via the Rest API.
2.	Only the user that has uploaded a file can use it.
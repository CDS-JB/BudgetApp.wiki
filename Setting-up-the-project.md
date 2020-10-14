### Setting up the database
To set up the database with the seed data follow these steps:
1. Open mongoDb compass
2. Connect to your localhost (mongodb://localhost:27017/?readPreference=primary&appname=MongoDB%20Compass&ssl=false)
3. Click 'Create Database'
4. Fill form in with 'budgetAppDb' as the database name and 'usersCollection' as the collection name.
5. Select 'Import Data', select Json as the file type and navigate to your the 'data' folder inside the budget app repository. Select 'users.json' and then press 'import'

6. Repeat for other collections.

Todo:
Use command line?
Add something into the project to do this if the database doesn't already exist?
Move to cloud so doesn't need to be set up by each user?

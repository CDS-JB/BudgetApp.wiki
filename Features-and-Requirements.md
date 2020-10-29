## Pages
### Signup/in
Allows users to sign up or sign in to the site, user data stored in database.<br />
Potentially integrate with google or facebook account?

### Dashboard
Main page of the site once user has logged in. Has some key information as well as links to other areas of the site.<br />
Potentially merge with other pages (Main budget page). Potentially some nice graphs and charts

### Budgeting page
Let user add income and expenditure and calculates their budget.<br />
Can be sorted by one off payments or yearly/monthly/weekly recurring income/expenditure. <br />
Sub pages for incoming and outgoing catagories. <br />
Possibly link to open banking api?

### Settings and user details
Page to allow user to tweak settings or themes as well as change their details (email address, linked accounts etc)

### Admin functionality?
Page to allow admins to view info for different users

### About us page?
Info about the team

## Requirements
Must support weekly income and outcome.  
Must support irregular income and outcome.  
Must be able to choose between weekly budget and monthly budget.  

Should include option to exclude savings from budget.
Should include option to select how much you would like to save each week/month.
Should be able to manually categorise income and outcome including regular (e.g. 'Car Costs').
Should be able to select your own budget - the app should then tell you how much that would save.

Could connect to open banking api to retrieve bank balances and direct debits which have already been deducted (users should be able to choose manual or Open Banking mode).  
Could connect accounts of partners together.

Users need to have accounts so we need to think about authentication, sessions, & cookies. - MM

Consider using packages that provide more advanced functionality like Calendars, and Graphs? - MM
## Things to do: 
* Once connected to a server see how the crawler will function and see if the current way of generating a csv file is optimial
  - Maybe it will be better to have 1 master sheet and write to that sheet every time using GOOGLE'S SHEET API.
  - Possibly use a database to hold everything -> functionality for that is already built just change DB so its not local. 
* Rather than download the CSV file right away create a downloadable button the user can click
* Add the option to allow the user to say how long of a delay between requests they want.
  - Ex: Wait 3 seconds then -> link 1 -> Wait 3 seconds then -> link 2 -> etc...

## Things to improve: 
* Continue to test if the CSV file function is working properly. Need to check on larger group of links.
* Improve errors when connecting to a site like socket timeout.

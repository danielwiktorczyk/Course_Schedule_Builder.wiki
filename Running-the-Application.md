Running the application involves running the Spring backend server, and then the React frontend server. More details to come

# Running the Springboot Backend Server
If you want to run either server, you'll need to run this first. 
- Make sure to pull for the latest version of the branch `developer/{BE or FE, depending on which team you're on}`

- Reimport Maven packages. This can be done by navigating to the Maven sidebar on the right in intelliJ, and clicking the refresh icon. This process reads the project's pom file (where we list all the dependencies we want), and if anything has been added / removed since you last imported, this updates the dependencies. 

- Build by running Maven `clean` and `package`. This can be done in terminal also, but using the same Maven sidebar, select both clean and package from the project's "Lifecycle" drop down list, and select the Run icon. 
- - `clean` deletes all the .jar files that are in your orange `target` folder. This is where your project was last built into, so this is why you must delete, or "clean" all that is there first. 
- - `package` then takes all your classes and dependencies, and packages them up into those above mentioned .jar files for executable code. This is why we had to clean before! 
- - If there is a build error, you might have tests that are failing. Make sure that all tests pass first before troubleshooting more. 

- Run the application by either using the terminal, or by clicking the run icon to the left of 
> `public static void main(String[] args) {
> 		SpringApplication.run(CourseApplication.class, args);
> 	}`
- - You could also do this by clicking the top right Run icon, if you have done the second method before!

- If all goes well, you should be able to have the BE running on `localhost:8080`! Nice job!

# Running the React Frontend Server
(will write in a few moments, just saving my work here now)
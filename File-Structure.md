File structure for the application:
````
app/
   | components/
     ... React Components
   | config/
     ... Server initialization & Database initialization
   | data/
         | [database instance]/
           ... Database configurations
                              |persistence/
                               ... Repositories and DAOs for database instance         
                              |model/
                               ... Database models
   | render/
   | router/
   | services/
   | util
spec/
views/
app.js
run.js
gulpfile.js
package.json
.eslintrc
````
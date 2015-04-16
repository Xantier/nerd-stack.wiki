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
     ... Render entry points for both server and client rendering
   | router/
     ... Express router files for views and APIs
   | services/
     ... Services for data fetching and manipulation 
   | util
     ... Utils
spec/
views/
app.js
run.js
gulpfile.js
package.json
.eslintrc
````
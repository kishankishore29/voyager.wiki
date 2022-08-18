Features in version `0.1.0`:
- `User` must be able to `sign up` and `login`
- `User` must be able to log out
- On login, user should view a list of posts
   - `post`: Contains text, image (at maximum 1) or both
- The user can take the following action:
   - Create a new post
   - Search using keywords to display posts containing those keywords
   - Like a post, users will not be able to see who liked their post, it will just be the count.
   - User must be able to edit his/her post.
   - User must be able to delete his/her post.
   - User must be able to comment on someone's post.
      - The comment should show the name of the user who made the comment.
- The application will also have a facts section
   - We will display random facts to the user

Design:
- Tech Stack:
  - `Programming Language`: `Golang`
  - `Relational Database`: `PostgreSQL`
  - `Text Database`: `MongoDB`
  - `Image Database`: `Imgur`
  - `Web framework`: `Gin`
  - `ORM`: 'GORM'
  - `Scripting Language`: `Python`
  - `Deployment`: `Heroku`
  - `Observability`: `Prometheus` and `Grafana`
  - `Message Queue/ Stream Processor`: `Confluent Kafka`



    
   

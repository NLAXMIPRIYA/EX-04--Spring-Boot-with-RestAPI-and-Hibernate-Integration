# EXPERIMENT 4

## Title
Spring Boot with REST API and Hibernate Integration

## Aim
To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it through REST APIs.

## Software Requirements
- Java JDK 17
- IntelliJ IDEA
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL Server
- MySQL Workbench
- Postman
- Maven

## Algorithm

1. Create a Spring Boot project with Spring Web, Spring Data JPA, and MySQL Driver dependencies.
2. Create a database named `movie_db` in MySQL.
3. Configure the database connection in `application.properties`.
4. Create a Movie entity with fields such as id, title, genre, year, and rating.
5. Create a MovieRepository interface extending JpaRepository.
6. Create a MovieController to define REST API endpoints for CRUD operations.
7. Run the Spring Boot application.
8. Test the REST APIs using Postman.
9. Verify the movie records in MySQL Workbench.

## Program Code

### 1. Database Creation

Open MySQL Workbench and execute:

```sql
CREATE DATABASE movie_db;
USE movie_db;
```

### 2. application.properties

Configure the database connection in `src/main/resources/application.properties`.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/movie_db
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

Replace `YOUR_MYSQL_PASSWORD` with your local MySQL password.

### 3. Movie.java

Create a package named `model` and create a Java class named `Movie.java`.

```java
package com.example.demo.model;

import jakarta.persistence.*;

@Entity
public class Movie {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String genre;
    private int year;
    private double rating;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getGenre() {
        return genre;
    }

    public void setGenre(String genre) {
        this.genre = genre;
    }

    public int getYear() {
        return year;
    }

    public void setYear(int year) {
        this.year = year;
    }

    public double getRating() {
        return rating;
    }

    public void setRating(double rating) {
        this.rating = rating;
    }
}
```

### 4. MovieRepository.java

Create a package named `repository` and an interface named `MovieRepository.java`.

```java
package com.example.demo.repository;

import com.example.demo.model.Movie;
import org.springframework.data.jpa.repository.JpaRepository;

public interface MovieRepository extends JpaRepository<Movie, Long> {
}
```

### 5. MovieController.java

Create a package named `controller` and a Java class named `MovieController.java`.

```java
package com.example.demo.controller;

import com.example.demo.model.Movie;
import com.example.demo.repository.MovieRepository;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/movies")
public class MovieController {

    @Autowired
    private MovieRepository repo;

    // GET ALL MOVIES
    @GetMapping
    public List<Movie> getAllMovies() {
        return repo.findAll();
    }

    // GET MOVIE BY ID
    @GetMapping("/{id}")
    public ResponseEntity<Movie> getMovieById(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    // ADD MOVIE
    @PostMapping
    public Movie addMovie(@RequestBody Movie movie) {
        return repo.save(movie);
    }

    // UPDATE MOVIE
    @PutMapping("/{id}")
    public ResponseEntity<Movie> updateMovie(
            @PathVariable Long id,
            @RequestBody Movie movieDetails) {

        return repo.findById(id).map(movie -> {
            movie.setTitle(movieDetails.getTitle());
            movie.setGenre(movieDetails.getGenre());
            movie.setYear(movieDetails.getYear());
            movie.setRating(movieDetails.getRating());

            return ResponseEntity.ok(repo.save(movie));

        }).orElse(ResponseEntity.notFound().build());
    }

    // DELETE MOVIE
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteMovie(@PathVariable Long id) {

        return repo.findById(id).map(movie -> {
            repo.delete(movie);
            return ResponseEntity.ok().<Void>build();

        }).orElse(ResponseEntity.notFound().build());
    }
}
```

## Execution Procedure

### Step 1: Create the Spring Boot Project

1. Open IntelliJ IDEA.
2. Create a new Spring Boot project named `movie-crud`.
3. Select Maven and Java 17.
4. Add Spring Web, Spring Data JPA, and MySQL Driver dependencies.
5. Generate and open the project.

### Step 2: Configure the Database

1. Open MySQL Workbench.
2. Create the database `movie_db`.
3. Configure the MySQL connection in `application.properties`.
4. Reload Maven dependencies if required.

### Step 3: Create Java Packages and Classes

Inside `com.example.demo`, create:
- `model` – contains `Movie.java`.
- `repository` – contains `MovieRepository.java`.
- `controller` – contains `MovieController.java`.

### Step 4: Run the Application

1. Open the main Spring Boot application class.
2. Click the Run button.
3. Check the console for successful application startup.
4. Hibernate automatically creates the movie table in MySQL.

### Step 5: Test REST APIs Using Postman

**1. Add a Movie**

- Method: POST
- URL: `http://localhost:8080/movies`
- Body → raw → JSON:


```json
{
    "title": "Interstellar",
    "genre": "Science Fiction",
    "year": 2014,
    "rating": 8.7
}
```

<img width="1600" height="764" alt="image" src="https://github.com/user-attachments/assets/69ffdb51-d5df-4154-ae09-bd713d7122b8" />


**2. Retrieve All Movies**

- Method: GET
- URL: `http://localhost:8080/movies`

<img width="959" height="458" alt="image" src="https://github.com/user-attachments/assets/cd7ae5d6-4279-4e04-8994-e66c5003cce8" />


**3. Retrieve Movie by ID**

- Method: GET
- URL: `http://localhost:8080/movies/1`

<img width="959" height="451" alt="image" src="https://github.com/user-attachments/assets/f8fbe853-aad7-4d48-9277-27f11d715d57" />


**4. Update Movie Details**

- Method: PUT
- URL: `http://localhost:8080/movies/1`
- Body → raw → JSON:

```json
{
    "title": "Interstellar",
    "genre": "Sci-Fi",
    "year": 2014,
    "rating": 9.0
}
```

<img width="959" height="455" alt="image" src="https://github.com/user-attachments/assets/fb29d108-488d-47be-a4d8-b7200c35626e" />


**5. Delete a Movie**

- Method: DELETE
- URL: `http://localhost:8080/movies/1`


<img width="959" height="431" alt="image" src="https://github.com/user-attachments/assets/05c459f9-d3d7-4ec6-9055-fdb1dc9d2f8f" />


## Database Verification

Open MySQL Workbench and execute:

```sql
USE movie_db;
SELECT * FROM movie;
```

<img width="803" height="248" alt="image" src="https://github.com/user-attachments/assets/d13e5494-f3b1-48f2-8b75-70d48d27bf8b" />


The movie records stored in the database can be viewed.

## Result

Thus, a Spring Boot application was successfully developed to store and retrieve movie details using Hibernate ORM and MySQL. REST APIs were implemented to perform Create, Read, Update, and Delete operations, and the application was tested using Postman.

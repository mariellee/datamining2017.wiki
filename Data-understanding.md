## Gathering data

#### Outline data requirements: 
- movies + metadata (actors, title, popularity, producer, genre, tags)
- ratings (user data, critics)

#### Verify data availability:
detailed movie dataset is available (https://www.kaggle.com/rounakbanik/the-movies-dataset, about 50.000 movies)
more data from IMDb -> ratings, userdata, critics (in progress)

#### Selection criteria:
We are going to use .csv files from movie dataset, following tables are important for reaching the goals:
keywords (tags of a movie)
movies (metadata, properties relevant for success factors)
credits (cast and crew as success factors)
ratings (ratings of each movie, user_ids for recommender system)
We are also going to take data directly from IMDb, following content is important for reaching the goals:
Ratings
Users
Critics

We loaded the data into RStudio. It is possible to use and read all of them.  

## Describing data

##### Movie
- id (identification of a movie)
- adult (boolean, determines if the movie is for adults or children)
- budget (shows how expensive the production of the movie has been)
- genres (a list of suitable genres)
- title (title of the movie)
- overview (short summary of the movie)
- popularity (?) 
- production_companies (list of production companies which had been involved)
- release_date (date of movie release)
- tagline (tagline of the movie)
- vote_average (average voting result from 1 to 10)
- vote_count (votes in total)

##### Credits
- cast (list of actors (id, character, name, gender) inside a movie
- crew (list of the crew (id, department, name, job, gender)
- id (movie id)

##### Keywords
- id (movie id)
- keywords (list of tags of a movie (id, name))

##### Ratings
- userid (id of the user who voted for the movie)
- movieid (movie id)
- rating (rating between 1.0-5.0)
- timestamp (time the vote was done)

The data fulfills all our requirements. The data contains several properties of a movie (actors, tags, genres, popularity) and informations regarding the rating (user ids, critics, average rating) which helps for building a recommender system and find out success factors which result in good ratings. Therefore the data includes most of relevant fields to reach our goals. 

Anyways we are looking for more data from IMDb such as ratings, critics and users. 

## Exploring data

1) Plotting the adult column of movies table shows that there are just “false” values. But the titles of the movies emphasize that most of the movies are also meant for adults. This aspects makes the values unusable as an success factor. 


2) Plotting the movies$budget and movies$revenue data shows a correlation between both columns. The plot regarding the relation popularity and budget shows that there are many missing (0) values for the budget column. The third plot shows that there are many missing (0) values for the revenue column as well.

 

3) Following columns contain lists as values, which are harder to evaluate. Important information which is listed inside a list is added as subitems: 
    - movies$production_companies
        - name
    - movies$genres 
        - id
        - name
    - keywords$keywords
        - id
        - name
    - credits$cast
        - cast_id
        - character
        - gender
        - name
    - credits$crew
        - credit_id
        - department
        - name
        - job
        - gender

    For important columns regarding the analyses (such as keywords$keywords), the list should be splitted into a new table using the subitems. 

4) The release date of the movies (movies$release_date) is between 1874 and 2017. Since there are few quite old films, there should be a boundary to eliminate some of them. 

5) The 10 most popular (movies$popularity) are listed below. It also shows the vote_average of each film. It seems that popularity does not stand for a good rating.  

6) The plot below shows counts of votes from different users (small dataset ratings). There are just a few users who has voted over 1000 times. The average count of ratings of a user is about 150 votes.
 

## Verifying data quality

There are few quality issues as mentioned above: 

- Lists as values -> split lists into new tables 
- Missing values -> more data 
- Unusable values -> remove them
- Different rating scales in scale uniformly

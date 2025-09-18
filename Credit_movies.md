```python
import pandas as pd
import numpy as np
```


```python
credits = pd.read_csv("ML_projects/tmdb_5000_credits.csv")
movies = pd.read_csv("ML_projects/tmdb_5000_movies.csv")
```


```python
movies = movies.merge(credits,on = "title")
movies
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>budget</th>
      <th>genres</th>
      <th>homepage</th>
      <th>id</th>
      <th>keywords</th>
      <th>original_language</th>
      <th>original_title</th>
      <th>overview</th>
      <th>popularity</th>
      <th>production_companies</th>
      <th>...</th>
      <th>runtime</th>
      <th>spoken_languages</th>
      <th>status</th>
      <th>tagline</th>
      <th>title</th>
      <th>vote_average</th>
      <th>vote_count</th>
      <th>movie_id</th>
      <th>cast</th>
      <th>crew</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>237000000</td>
      <td>[{"id": 28, "name": "Action"}, {"id": 12, "nam...</td>
      <td>http://www.avatarmovie.com/</td>
      <td>19995</td>
      <td>[{"id": 1463, "name": "culture clash"}, {"id":...</td>
      <td>en</td>
      <td>Avatar</td>
      <td>In the 22nd century, a paraplegic Marine is di...</td>
      <td>150.437577</td>
      <td>[{"name": "Ingenious Film Partners", "id": 289...</td>
      <td>...</td>
      <td>162.0</td>
      <td>[{"iso_639_1": "en", "name": "English"}, {"iso...</td>
      <td>Released</td>
      <td>Enter the World of Pandora.</td>
      <td>Avatar</td>
      <td>7.2</td>
      <td>11800</td>
      <td>19995</td>
      <td>[{"cast_id": 242, "character": "Jake Sully", "...</td>
      <td>[{"credit_id": "52fe48009251416c750aca23", "de...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>300000000</td>
      <td>[{"id": 12, "name": "Adventure"}, {"id": 14, "...</td>
      <td>http://disney.go.com/disneypictures/pirates/</td>
      <td>285</td>
      <td>[{"id": 270, "name": "ocean"}, {"id": 726, "na...</td>
      <td>en</td>
      <td>Pirates of the Caribbean: At World's End</td>
      <td>Captain Barbossa, long believed to be dead, ha...</td>
      <td>139.082615</td>
      <td>[{"name": "Walt Disney Pictures", "id": 2}, {"...</td>
      <td>...</td>
      <td>169.0</td>
      <td>[{"iso_639_1": "en", "name": "English"}]</td>
      <td>Released</td>
      <td>At the end of the world, the adventure begins.</td>
      <td>Pirates of the Caribbean: At World's End</td>
      <td>6.9</td>
      <td>4500</td>
      <td>285</td>
      <td>[{"cast_id": 4, "character": "Captain Jack Spa...</td>
      <td>[{"credit_id": "52fe4232c3a36847f800b579", "de...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>245000000</td>
      <td>[{"id": 28, "name": "Action"}, {"id": 12, "nam...</td>
      <td>http://www.sonypictures.com/movies/spectre/</td>
      <td>206647</td>
      <td>[{"id": 470, "name": "spy"}, {"id": 818, "name...</td>
      <td>en</td>
      <td>Spectre</td>
      <td>A cryptic message from Bond’s past sends him o...</td>
      <td>107.376788</td>
      <td>[{"name": "Columbia Pictures", "id": 5}, {"nam...</td>
      <td>...</td>
      <td>148.0</td>
      <td>[{"iso_639_1": "fr", "name": "Fran\u00e7ais"},...</td>
      <td>Released</td>
      <td>A Plan No One Escapes</td>
      <td>Spectre</td>
      <td>6.3</td>
      <td>4466</td>
      <td>206647</td>
      <td>[{"cast_id": 1, "character": "James Bond", "cr...</td>
      <td>[{"credit_id": "54805967c3a36829b5002c41", "de...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>250000000</td>
      <td>[{"id": 28, "name": "Action"}, {"id": 80, "nam...</td>
      <td>http://www.thedarkknightrises.com/</td>
      <td>49026</td>
      <td>[{"id": 849, "name": "dc comics"}, {"id": 853,...</td>
      <td>en</td>
      <td>The Dark Knight Rises</td>
      <td>Following the death of District Attorney Harve...</td>
      <td>112.312950</td>
      <td>[{"name": "Legendary Pictures", "id": 923}, {"...</td>
      <td>...</td>
      <td>165.0</td>
      <td>[{"iso_639_1": "en", "name": "English"}]</td>
      <td>Released</td>
      <td>The Legend Ends</td>
      <td>The Dark Knight Rises</td>
      <td>7.6</td>
      <td>9106</td>
      <td>49026</td>
      <td>[{"cast_id": 2, "character": "Bruce Wayne / Ba...</td>
      <td>[{"credit_id": "52fe4781c3a36847f81398c3", "de...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>260000000</td>
      <td>[{"id": 28, "name": "Action"}, {"id": 12, "nam...</td>
      <td>http://movies.disney.com/john-carter</td>
      <td>49529</td>
      <td>[{"id": 818, "name": "based on novel"}, {"id":...</td>
      <td>en</td>
      <td>John Carter</td>
      <td>John Carter is a war-weary, former military ca...</td>
      <td>43.926995</td>
      <td>[{"name": "Walt Disney Pictures", "id": 2}]</td>
      <td>...</td>
      <td>132.0</td>
      <td>[{"iso_639_1": "en", "name": "English"}]</td>
      <td>Released</td>
      <td>Lost in our world, found in another.</td>
      <td>John Carter</td>
      <td>6.1</td>
      <td>2124</td>
      <td>49529</td>
      <td>[{"cast_id": 5, "character": "John Carter", "c...</td>
      <td>[{"credit_id": "52fe479ac3a36847f813eaa3", "de...</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>4804</th>
      <td>220000</td>
      <td>[{"id": 28, "name": "Action"}, {"id": 80, "nam...</td>
      <td>NaN</td>
      <td>9367</td>
      <td>[{"id": 5616, "name": "united states\u2013mexi...</td>
      <td>es</td>
      <td>El Mariachi</td>
      <td>El Mariachi just wants to play his guitar and ...</td>
      <td>14.269792</td>
      <td>[{"name": "Columbia Pictures", "id": 5}]</td>
      <td>...</td>
      <td>81.0</td>
      <td>[{"iso_639_1": "es", "name": "Espa\u00f1ol"}]</td>
      <td>Released</td>
      <td>He didn't come looking for trouble, but troubl...</td>
      <td>El Mariachi</td>
      <td>6.6</td>
      <td>238</td>
      <td>9367</td>
      <td>[{"cast_id": 1, "character": "El Mariachi", "c...</td>
      <td>[{"credit_id": "52fe44eec3a36847f80b280b", "de...</td>
    </tr>
    <tr>
      <th>4805</th>
      <td>9000</td>
      <td>[{"id": 35, "name": "Comedy"}, {"id": 10749, "...</td>
      <td>NaN</td>
      <td>72766</td>
      <td>[]</td>
      <td>en</td>
      <td>Newlyweds</td>
      <td>A newlywed couple's honeymoon is upended by th...</td>
      <td>0.642552</td>
      <td>[]</td>
      <td>...</td>
      <td>85.0</td>
      <td>[]</td>
      <td>Released</td>
      <td>A newlywed couple's honeymoon is upended by th...</td>
      <td>Newlyweds</td>
      <td>5.9</td>
      <td>5</td>
      <td>72766</td>
      <td>[{"cast_id": 1, "character": "Buzzy", "credit_...</td>
      <td>[{"credit_id": "52fe487dc3a368484e0fb013", "de...</td>
    </tr>
    <tr>
      <th>4806</th>
      <td>0</td>
      <td>[{"id": 35, "name": "Comedy"}, {"id": 18, "nam...</td>
      <td>http://www.hallmarkchannel.com/signedsealeddel...</td>
      <td>231617</td>
      <td>[{"id": 248, "name": "date"}, {"id": 699, "nam...</td>
      <td>en</td>
      <td>Signed, Sealed, Delivered</td>
      <td>"Signed, Sealed, Delivered" introduces a dedic...</td>
      <td>1.444476</td>
      <td>[{"name": "Front Street Pictures", "id": 3958}...</td>
      <td>...</td>
      <td>120.0</td>
      <td>[{"iso_639_1": "en", "name": "English"}]</td>
      <td>Released</td>
      <td>NaN</td>
      <td>Signed, Sealed, Delivered</td>
      <td>7.0</td>
      <td>6</td>
      <td>231617</td>
      <td>[{"cast_id": 8, "character": "Oliver O\u2019To...</td>
      <td>[{"credit_id": "52fe4df3c3a36847f8275ecf", "de...</td>
    </tr>
    <tr>
      <th>4807</th>
      <td>0</td>
      <td>[]</td>
      <td>http://shanghaicalling.com/</td>
      <td>126186</td>
      <td>[]</td>
      <td>en</td>
      <td>Shanghai Calling</td>
      <td>When ambitious New York attorney Sam is sent t...</td>
      <td>0.857008</td>
      <td>[]</td>
      <td>...</td>
      <td>98.0</td>
      <td>[{"iso_639_1": "en", "name": "English"}]</td>
      <td>Released</td>
      <td>A New Yorker in Shanghai</td>
      <td>Shanghai Calling</td>
      <td>5.7</td>
      <td>7</td>
      <td>126186</td>
      <td>[{"cast_id": 3, "character": "Sam", "credit_id...</td>
      <td>[{"credit_id": "52fe4ad9c3a368484e16a36b", "de...</td>
    </tr>
    <tr>
      <th>4808</th>
      <td>0</td>
      <td>[{"id": 99, "name": "Documentary"}]</td>
      <td>NaN</td>
      <td>25975</td>
      <td>[{"id": 1523, "name": "obsession"}, {"id": 224...</td>
      <td>en</td>
      <td>My Date with Drew</td>
      <td>Ever since the second grade when he first saw ...</td>
      <td>1.929883</td>
      <td>[{"name": "rusty bear entertainment", "id": 87...</td>
      <td>...</td>
      <td>90.0</td>
      <td>[{"iso_639_1": "en", "name": "English"}]</td>
      <td>Released</td>
      <td>NaN</td>
      <td>My Date with Drew</td>
      <td>6.3</td>
      <td>16</td>
      <td>25975</td>
      <td>[{"cast_id": 3, "character": "Herself", "credi...</td>
      <td>[{"credit_id": "58ce021b9251415a390165d9", "de...</td>
    </tr>
  </tbody>
</table>
<p>4809 rows × 23 columns</p>
</div>




```python
movies = movies[["genres","id","title","keywords","overview","cast","crew"]]

```


```python
movies.info()
```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 4809 entries, 0 to 4808
    Data columns (total 7 columns):
     #   Column    Non-Null Count  Dtype 
    ---  ------    --------------  ----- 
     0   genres    4809 non-null   object
     1   id        4809 non-null   int64 
     2   title     4809 non-null   object
     3   keywords  4809 non-null   object
     4   overview  4806 non-null   object
     5   cast      4809 non-null   object
     6   crew      4809 non-null   object
    dtypes: int64(1), object(6)
    memory usage: 263.1+ KB
    


```python
movies.dropna(inplace = True)
```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\3024812739.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies.dropna(inplace = True)
    


```python
# movies["genres"].head(1)
movies.iloc[0].genres #list of dictionary 
```




    '[{"id": 28, "name": "Action"}, {"id": 12, "name": "Adventure"}, {"id": 14, "name": "Fantasy"}, {"id": 878, "name": "Science Fiction"}]'




```python
def convert(obj):
    li = []
    # # All items in li are string we need to convert it into int so use import ast and literal_eval fun

    for i in ast.literal_eval(obj):
        li.append(i["name"])  
    return li
```


```python
convert('[{"id": 28, "name": "Action"}, {"id": 12, "name": "Adventure"}, {"id": 14, "name": "Fantasy"}, {"id": 878, "name": "Science Fiction"}]')

# All items in li are string we need to convert it into int so use import ast and literal_eval fun


```


    ---------------------------------------------------------------------------

    NameError                                 Traceback (most recent call last)

    Cell In[60], line 1
    ----> 1 convert('[{"id": 28, "name": "Action"}, {"id": 12, "name": "Adventure"}, {"id": 14, "name": "Fantasy"}, {"id": 878, "name": "Science Fiction"}]')
    

    Cell In[58], line 5, in convert(obj)
          2 li = []
          3 # # All items in li are string we need to convert it into int so use import ast and literal_eval fun
    ----> 5 for i in ast.literal_eval(obj):
          6     li.append(i["name"])  
          7 return li
    

    NameError: name 'ast' is not defined



```python
import ast
ast.literal_eval('[{"id": 28, "name": "Action"}, {"id": 12, "name": "Adventure"}, {"id": 14, "name": "Fantasy"}, {"id": 878, "name": "Science Fiction"}]')
```




    [{'id': 28, 'name': 'Action'},
     {'id': 12, 'name': 'Adventure'},
     {'id': 14, 'name': 'Fantasy'},
     {'id': 878, 'name': 'Science Fiction'}]




```python
# apply convert() to all genres
movies["genres"] = movies["genres"].apply(convert)
```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\797875475.py:2: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies["genres"] = movies["genres"].apply(convert)
    


```python
movies.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>genres</th>
      <th>id</th>
      <th>title</th>
      <th>keywords</th>
      <th>overview</th>
      <th>cast</th>
      <th>crew</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>[Action, Adventure, Fantasy, Science Fiction]</td>
      <td>19995</td>
      <td>Avatar</td>
      <td>[{"id": 1463, "name": "culture clash"}, {"id":...</td>
      <td>In the 22nd century, a paraplegic Marine is di...</td>
      <td>[{"cast_id": 242, "character": "Jake Sully", "...</td>
      <td>[{"credit_id": "52fe48009251416c750aca23", "de...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>[Adventure, Fantasy, Action]</td>
      <td>285</td>
      <td>Pirates of the Caribbean: At World's End</td>
      <td>[{"id": 270, "name": "ocean"}, {"id": 726, "na...</td>
      <td>Captain Barbossa, long believed to be dead, ha...</td>
      <td>[{"cast_id": 4, "character": "Captain Jack Spa...</td>
      <td>[{"credit_id": "52fe4232c3a36847f800b579", "de...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>[Action, Adventure, Crime]</td>
      <td>206647</td>
      <td>Spectre</td>
      <td>[{"id": 470, "name": "spy"}, {"id": 818, "name...</td>
      <td>A cryptic message from Bond’s past sends him o...</td>
      <td>[{"cast_id": 1, "character": "James Bond", "cr...</td>
      <td>[{"credit_id": "54805967c3a36829b5002c41", "de...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>[Action, Crime, Drama, Thriller]</td>
      <td>49026</td>
      <td>The Dark Knight Rises</td>
      <td>[{"id": 849, "name": "dc comics"}, {"id": 853,...</td>
      <td>Following the death of District Attorney Harve...</td>
      <td>[{"cast_id": 2, "character": "Bruce Wayne / Ba...</td>
      <td>[{"credit_id": "52fe4781c3a36847f81398c3", "de...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>[Action, Adventure, Science Fiction]</td>
      <td>49529</td>
      <td>John Carter</td>
      <td>[{"id": 818, "name": "based on novel"}, {"id":...</td>
      <td>John Carter is a war-weary, former military ca...</td>
      <td>[{"cast_id": 5, "character": "John Carter", "c...</td>
      <td>[{"credit_id": "52fe479ac3a36847f813eaa3", "de...</td>
    </tr>
  </tbody>
</table>
</div>




```python
movies["keywords"] = movies["keywords"].apply(convert)
movies
```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\3744914536.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies["keywords"] = movies["keywords"].apply(convert)
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>genres</th>
      <th>id</th>
      <th>title</th>
      <th>keywords</th>
      <th>overview</th>
      <th>cast</th>
      <th>crew</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>[Action, Adventure, Fantasy, Science Fiction]</td>
      <td>19995</td>
      <td>Avatar</td>
      <td>[culture clash, future, space war, space colon...</td>
      <td>In the 22nd century, a paraplegic Marine is di...</td>
      <td>[{"cast_id": 242, "character": "Jake Sully", "...</td>
      <td>[{"credit_id": "52fe48009251416c750aca23", "de...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>[Adventure, Fantasy, Action]</td>
      <td>285</td>
      <td>Pirates of the Caribbean: At World's End</td>
      <td>[ocean, drug abuse, exotic island, east india ...</td>
      <td>Captain Barbossa, long believed to be dead, ha...</td>
      <td>[{"cast_id": 4, "character": "Captain Jack Spa...</td>
      <td>[{"credit_id": "52fe4232c3a36847f800b579", "de...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>[Action, Adventure, Crime]</td>
      <td>206647</td>
      <td>Spectre</td>
      <td>[spy, based on novel, secret agent, sequel, mi...</td>
      <td>A cryptic message from Bond’s past sends him o...</td>
      <td>[{"cast_id": 1, "character": "James Bond", "cr...</td>
      <td>[{"credit_id": "54805967c3a36829b5002c41", "de...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>[Action, Crime, Drama, Thriller]</td>
      <td>49026</td>
      <td>The Dark Knight Rises</td>
      <td>[dc comics, crime fighter, terrorist, secret i...</td>
      <td>Following the death of District Attorney Harve...</td>
      <td>[{"cast_id": 2, "character": "Bruce Wayne / Ba...</td>
      <td>[{"credit_id": "52fe4781c3a36847f81398c3", "de...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>[Action, Adventure, Science Fiction]</td>
      <td>49529</td>
      <td>John Carter</td>
      <td>[based on novel, mars, medallion, space travel...</td>
      <td>John Carter is a war-weary, former military ca...</td>
      <td>[{"cast_id": 5, "character": "John Carter", "c...</td>
      <td>[{"credit_id": "52fe479ac3a36847f813eaa3", "de...</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>4804</th>
      <td>[Action, Crime, Thriller]</td>
      <td>9367</td>
      <td>El Mariachi</td>
      <td>[united states–mexico barrier, legs, arms, pap...</td>
      <td>El Mariachi just wants to play his guitar and ...</td>
      <td>[{"cast_id": 1, "character": "El Mariachi", "c...</td>
      <td>[{"credit_id": "52fe44eec3a36847f80b280b", "de...</td>
    </tr>
    <tr>
      <th>4805</th>
      <td>[Comedy, Romance]</td>
      <td>72766</td>
      <td>Newlyweds</td>
      <td>[]</td>
      <td>A newlywed couple's honeymoon is upended by th...</td>
      <td>[{"cast_id": 1, "character": "Buzzy", "credit_...</td>
      <td>[{"credit_id": "52fe487dc3a368484e0fb013", "de...</td>
    </tr>
    <tr>
      <th>4806</th>
      <td>[Comedy, Drama, Romance, TV Movie]</td>
      <td>231617</td>
      <td>Signed, Sealed, Delivered</td>
      <td>[date, love at first sight, narration, investi...</td>
      <td>"Signed, Sealed, Delivered" introduces a dedic...</td>
      <td>[{"cast_id": 8, "character": "Oliver O\u2019To...</td>
      <td>[{"credit_id": "52fe4df3c3a36847f8275ecf", "de...</td>
    </tr>
    <tr>
      <th>4807</th>
      <td>[]</td>
      <td>126186</td>
      <td>Shanghai Calling</td>
      <td>[]</td>
      <td>When ambitious New York attorney Sam is sent t...</td>
      <td>[{"cast_id": 3, "character": "Sam", "credit_id...</td>
      <td>[{"credit_id": "52fe4ad9c3a368484e16a36b", "de...</td>
    </tr>
    <tr>
      <th>4808</th>
      <td>[Documentary]</td>
      <td>25975</td>
      <td>My Date with Drew</td>
      <td>[obsession, camcorder, crush, dream girl]</td>
      <td>Ever since the second grade when he first saw ...</td>
      <td>[{"cast_id": 3, "character": "Herself", "credi...</td>
      <td>[{"credit_id": "58ce021b9251415a390165d9", "de...</td>
    </tr>
  </tbody>
</table>
<p>4806 rows × 7 columns</p>
</div>




```python
def cast_fetch(obj):
    li = []
    counter =0 
    for i in ast.literal_eval(obj):
            if counter !=3:
                li.append(i["name"]) 
                counter+=1
            else:
                break
    return li
```


```python

movies["cast"] = movies["cast"].apply(cast_fetch)
movies
```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\2748064971.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies["cast"] = movies["cast"].apply(cast_fetch)
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>genres</th>
      <th>id</th>
      <th>title</th>
      <th>keywords</th>
      <th>overview</th>
      <th>cast</th>
      <th>crew</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>[Action, Adventure, Fantasy, Science Fiction]</td>
      <td>19995</td>
      <td>Avatar</td>
      <td>[culture clash, future, space war, space colon...</td>
      <td>In the 22nd century, a paraplegic Marine is di...</td>
      <td>[Sam Worthington, Zoe Saldana, Sigourney Weaver]</td>
      <td>[{"credit_id": "52fe48009251416c750aca23", "de...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>[Adventure, Fantasy, Action]</td>
      <td>285</td>
      <td>Pirates of the Caribbean: At World's End</td>
      <td>[ocean, drug abuse, exotic island, east india ...</td>
      <td>Captain Barbossa, long believed to be dead, ha...</td>
      <td>[Johnny Depp, Orlando Bloom, Keira Knightley]</td>
      <td>[{"credit_id": "52fe4232c3a36847f800b579", "de...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>[Action, Adventure, Crime]</td>
      <td>206647</td>
      <td>Spectre</td>
      <td>[spy, based on novel, secret agent, sequel, mi...</td>
      <td>A cryptic message from Bond’s past sends him o...</td>
      <td>[Daniel Craig, Christoph Waltz, Léa Seydoux]</td>
      <td>[{"credit_id": "54805967c3a36829b5002c41", "de...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>[Action, Crime, Drama, Thriller]</td>
      <td>49026</td>
      <td>The Dark Knight Rises</td>
      <td>[dc comics, crime fighter, terrorist, secret i...</td>
      <td>Following the death of District Attorney Harve...</td>
      <td>[Christian Bale, Michael Caine, Gary Oldman]</td>
      <td>[{"credit_id": "52fe4781c3a36847f81398c3", "de...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>[Action, Adventure, Science Fiction]</td>
      <td>49529</td>
      <td>John Carter</td>
      <td>[based on novel, mars, medallion, space travel...</td>
      <td>John Carter is a war-weary, former military ca...</td>
      <td>[Taylor Kitsch, Lynn Collins, Samantha Morton]</td>
      <td>[{"credit_id": "52fe479ac3a36847f813eaa3", "de...</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>4804</th>
      <td>[Action, Crime, Thriller]</td>
      <td>9367</td>
      <td>El Mariachi</td>
      <td>[united states–mexico barrier, legs, arms, pap...</td>
      <td>El Mariachi just wants to play his guitar and ...</td>
      <td>[Carlos Gallardo, Jaime de Hoyos, Peter Marqua...</td>
      <td>[{"credit_id": "52fe44eec3a36847f80b280b", "de...</td>
    </tr>
    <tr>
      <th>4805</th>
      <td>[Comedy, Romance]</td>
      <td>72766</td>
      <td>Newlyweds</td>
      <td>[]</td>
      <td>A newlywed couple's honeymoon is upended by th...</td>
      <td>[Edward Burns, Kerry Bishé, Marsha Dietlein]</td>
      <td>[{"credit_id": "52fe487dc3a368484e0fb013", "de...</td>
    </tr>
    <tr>
      <th>4806</th>
      <td>[Comedy, Drama, Romance, TV Movie]</td>
      <td>231617</td>
      <td>Signed, Sealed, Delivered</td>
      <td>[date, love at first sight, narration, investi...</td>
      <td>"Signed, Sealed, Delivered" introduces a dedic...</td>
      <td>[Eric Mabius, Kristin Booth, Crystal Lowe]</td>
      <td>[{"credit_id": "52fe4df3c3a36847f8275ecf", "de...</td>
    </tr>
    <tr>
      <th>4807</th>
      <td>[]</td>
      <td>126186</td>
      <td>Shanghai Calling</td>
      <td>[]</td>
      <td>When ambitious New York attorney Sam is sent t...</td>
      <td>[Daniel Henney, Eliza Coupe, Bill Paxton]</td>
      <td>[{"credit_id": "52fe4ad9c3a368484e16a36b", "de...</td>
    </tr>
    <tr>
      <th>4808</th>
      <td>[Documentary]</td>
      <td>25975</td>
      <td>My Date with Drew</td>
      <td>[obsession, camcorder, crush, dream girl]</td>
      <td>Ever since the second grade when he first saw ...</td>
      <td>[Drew Barrymore, Brian Herzlinger, Corey Feldman]</td>
      <td>[{"credit_id": "58ce021b9251415a390165d9", "de...</td>
    </tr>
  </tbody>
</table>
<p>4806 rows × 7 columns</p>
</div>




```python
# clean crew

def director_fetch(obj):
    li = []
    
    for i in ast.literal_eval(obj):
        if i['job']== "Director":
            li.append(i["name"]) 
            break
    return li
```


```python

movies["crew"] = movies["crew"].apply(director_fetch)
movies
```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\3033074945.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies["crew"] = movies["crew"].apply(director_fetch)
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>genres</th>
      <th>id</th>
      <th>title</th>
      <th>keywords</th>
      <th>overview</th>
      <th>cast</th>
      <th>crew</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>[Action, Adventure, Fantasy, Science Fiction]</td>
      <td>19995</td>
      <td>Avatar</td>
      <td>[culture clash, future, space war, space colon...</td>
      <td>In the 22nd century, a paraplegic Marine is di...</td>
      <td>[Sam Worthington, Zoe Saldana, Sigourney Weaver]</td>
      <td>[James Cameron]</td>
    </tr>
    <tr>
      <th>1</th>
      <td>[Adventure, Fantasy, Action]</td>
      <td>285</td>
      <td>Pirates of the Caribbean: At World's End</td>
      <td>[ocean, drug abuse, exotic island, east india ...</td>
      <td>Captain Barbossa, long believed to be dead, ha...</td>
      <td>[Johnny Depp, Orlando Bloom, Keira Knightley]</td>
      <td>[Gore Verbinski]</td>
    </tr>
    <tr>
      <th>2</th>
      <td>[Action, Adventure, Crime]</td>
      <td>206647</td>
      <td>Spectre</td>
      <td>[spy, based on novel, secret agent, sequel, mi...</td>
      <td>A cryptic message from Bond’s past sends him o...</td>
      <td>[Daniel Craig, Christoph Waltz, Léa Seydoux]</td>
      <td>[Sam Mendes]</td>
    </tr>
    <tr>
      <th>3</th>
      <td>[Action, Crime, Drama, Thriller]</td>
      <td>49026</td>
      <td>The Dark Knight Rises</td>
      <td>[dc comics, crime fighter, terrorist, secret i...</td>
      <td>Following the death of District Attorney Harve...</td>
      <td>[Christian Bale, Michael Caine, Gary Oldman]</td>
      <td>[Christopher Nolan]</td>
    </tr>
    <tr>
      <th>4</th>
      <td>[Action, Adventure, Science Fiction]</td>
      <td>49529</td>
      <td>John Carter</td>
      <td>[based on novel, mars, medallion, space travel...</td>
      <td>John Carter is a war-weary, former military ca...</td>
      <td>[Taylor Kitsch, Lynn Collins, Samantha Morton]</td>
      <td>[Andrew Stanton]</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>4804</th>
      <td>[Action, Crime, Thriller]</td>
      <td>9367</td>
      <td>El Mariachi</td>
      <td>[united states–mexico barrier, legs, arms, pap...</td>
      <td>El Mariachi just wants to play his guitar and ...</td>
      <td>[Carlos Gallardo, Jaime de Hoyos, Peter Marqua...</td>
      <td>[Robert Rodriguez]</td>
    </tr>
    <tr>
      <th>4805</th>
      <td>[Comedy, Romance]</td>
      <td>72766</td>
      <td>Newlyweds</td>
      <td>[]</td>
      <td>A newlywed couple's honeymoon is upended by th...</td>
      <td>[Edward Burns, Kerry Bishé, Marsha Dietlein]</td>
      <td>[Edward Burns]</td>
    </tr>
    <tr>
      <th>4806</th>
      <td>[Comedy, Drama, Romance, TV Movie]</td>
      <td>231617</td>
      <td>Signed, Sealed, Delivered</td>
      <td>[date, love at first sight, narration, investi...</td>
      <td>"Signed, Sealed, Delivered" introduces a dedic...</td>
      <td>[Eric Mabius, Kristin Booth, Crystal Lowe]</td>
      <td>[Scott Smith]</td>
    </tr>
    <tr>
      <th>4807</th>
      <td>[]</td>
      <td>126186</td>
      <td>Shanghai Calling</td>
      <td>[]</td>
      <td>When ambitious New York attorney Sam is sent t...</td>
      <td>[Daniel Henney, Eliza Coupe, Bill Paxton]</td>
      <td>[Daniel Hsia]</td>
    </tr>
    <tr>
      <th>4808</th>
      <td>[Documentary]</td>
      <td>25975</td>
      <td>My Date with Drew</td>
      <td>[obsession, camcorder, crush, dream girl]</td>
      <td>Ever since the second grade when he first saw ...</td>
      <td>[Drew Barrymore, Brian Herzlinger, Corey Feldman]</td>
      <td>[Brian Herzlinger]</td>
    </tr>
  </tbody>
</table>
<p>4806 rows × 7 columns</p>
</div>




```python
 movies.iloc[0].cast
```




    ['Sam Worthington', 'Zoe Saldana', 'Sigourney Weaver']




```python
# clean overview
movies["overview"] = movies["overview"].apply(lambda x:x.split())
```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\2435773286.py:2: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies["overview"] = movies["overview"].apply(lambda x:x.split())
    


```python
movies .head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>genres</th>
      <th>id</th>
      <th>title</th>
      <th>keywords</th>
      <th>overview</th>
      <th>cast</th>
      <th>crew</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>[Action, Adventure, Fantasy, Science Fiction]</td>
      <td>19995</td>
      <td>Avatar</td>
      <td>[culture clash, future, space war, space colon...</td>
      <td>[In, the, 22nd, century,, a, paraplegic, Marin...</td>
      <td>[Sam Worthington, Zoe Saldana, Sigourney Weaver]</td>
      <td>[James Cameron]</td>
    </tr>
    <tr>
      <th>1</th>
      <td>[Adventure, Fantasy, Action]</td>
      <td>285</td>
      <td>Pirates of the Caribbean: At World's End</td>
      <td>[ocean, drug abuse, exotic island, east india ...</td>
      <td>[Captain, Barbossa,, long, believed, to, be, d...</td>
      <td>[Johnny Depp, Orlando Bloom, Keira Knightley]</td>
      <td>[Gore Verbinski]</td>
    </tr>
    <tr>
      <th>2</th>
      <td>[Action, Adventure, Crime]</td>
      <td>206647</td>
      <td>Spectre</td>
      <td>[spy, based on novel, secret agent, sequel, mi...</td>
      <td>[A, cryptic, message, from, Bond’s, past, send...</td>
      <td>[Daniel Craig, Christoph Waltz, Léa Seydoux]</td>
      <td>[Sam Mendes]</td>
    </tr>
    <tr>
      <th>3</th>
      <td>[Action, Crime, Drama, Thriller]</td>
      <td>49026</td>
      <td>The Dark Knight Rises</td>
      <td>[dc comics, crime fighter, terrorist, secret i...</td>
      <td>[Following, the, death, of, District, Attorney...</td>
      <td>[Christian Bale, Michael Caine, Gary Oldman]</td>
      <td>[Christopher Nolan]</td>
    </tr>
    <tr>
      <th>4</th>
      <td>[Action, Adventure, Science Fiction]</td>
      <td>49529</td>
      <td>John Carter</td>
      <td>[based on novel, mars, medallion, space travel...</td>
      <td>[John, Carter, is, a, war-weary,, former, mili...</td>
      <td>[Taylor Kitsch, Lynn Collins, Samantha Morton]</td>
      <td>[Andrew Stanton]</td>
    </tr>
  </tbody>
</table>
</div>




```python
# remove spaces
movies["cast"]=movies["cast"].apply(lambda x:[i.replace(" ","") for i in x])
movies["genres"]=movies["genres"].apply(lambda x:[i.replace(" ","") for i in x])
movies["crew"]=movies["crew"].apply(lambda x:[i.replace(" ","") for i in x])
movies["keywords"]=movies["keywords"].apply(lambda x:[i.replace(" ","") for i in x])
movies
```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\1815701416.py:2: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies["cast"]=movies["cast"].apply(lambda x:[i.replace(" ","") for i in x])
    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\1815701416.py:3: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies["genres"]=movies["genres"].apply(lambda x:[i.replace(" ","") for i in x])
    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\1815701416.py:4: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies["crew"]=movies["crew"].apply(lambda x:[i.replace(" ","") for i in x])
    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\1815701416.py:5: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies["keywords"]=movies["keywords"].apply(lambda x:[i.replace(" ","") for i in x])
    




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>genres</th>
      <th>id</th>
      <th>title</th>
      <th>keywords</th>
      <th>overview</th>
      <th>cast</th>
      <th>crew</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>[Action, Adventure, Fantasy, ScienceFiction]</td>
      <td>19995</td>
      <td>Avatar</td>
      <td>[cultureclash, future, spacewar, spacecolony, ...</td>
      <td>[In, the, 22nd, century,, a, paraplegic, Marin...</td>
      <td>[SamWorthington, ZoeSaldana, SigourneyWeaver]</td>
      <td>[JamesCameron]</td>
    </tr>
    <tr>
      <th>1</th>
      <td>[Adventure, Fantasy, Action]</td>
      <td>285</td>
      <td>Pirates of the Caribbean: At World's End</td>
      <td>[ocean, drugabuse, exoticisland, eastindiatrad...</td>
      <td>[Captain, Barbossa,, long, believed, to, be, d...</td>
      <td>[JohnnyDepp, OrlandoBloom, KeiraKnightley]</td>
      <td>[GoreVerbinski]</td>
    </tr>
    <tr>
      <th>2</th>
      <td>[Action, Adventure, Crime]</td>
      <td>206647</td>
      <td>Spectre</td>
      <td>[spy, basedonnovel, secretagent, sequel, mi6, ...</td>
      <td>[A, cryptic, message, from, Bond’s, past, send...</td>
      <td>[DanielCraig, ChristophWaltz, LéaSeydoux]</td>
      <td>[SamMendes]</td>
    </tr>
    <tr>
      <th>3</th>
      <td>[Action, Crime, Drama, Thriller]</td>
      <td>49026</td>
      <td>The Dark Knight Rises</td>
      <td>[dccomics, crimefighter, terrorist, secretiden...</td>
      <td>[Following, the, death, of, District, Attorney...</td>
      <td>[ChristianBale, MichaelCaine, GaryOldman]</td>
      <td>[ChristopherNolan]</td>
    </tr>
    <tr>
      <th>4</th>
      <td>[Action, Adventure, ScienceFiction]</td>
      <td>49529</td>
      <td>John Carter</td>
      <td>[basedonnovel, mars, medallion, spacetravel, p...</td>
      <td>[John, Carter, is, a, war-weary,, former, mili...</td>
      <td>[TaylorKitsch, LynnCollins, SamanthaMorton]</td>
      <td>[AndrewStanton]</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>4804</th>
      <td>[Action, Crime, Thriller]</td>
      <td>9367</td>
      <td>El Mariachi</td>
      <td>[unitedstates–mexicobarrier, legs, arms, paper...</td>
      <td>[El, Mariachi, just, wants, to, play, his, gui...</td>
      <td>[CarlosGallardo, JaimedeHoyos, PeterMarquardt]</td>
      <td>[RobertRodriguez]</td>
    </tr>
    <tr>
      <th>4805</th>
      <td>[Comedy, Romance]</td>
      <td>72766</td>
      <td>Newlyweds</td>
      <td>[]</td>
      <td>[A, newlywed, couple's, honeymoon, is, upended...</td>
      <td>[EdwardBurns, KerryBishé, MarshaDietlein]</td>
      <td>[EdwardBurns]</td>
    </tr>
    <tr>
      <th>4806</th>
      <td>[Comedy, Drama, Romance, TVMovie]</td>
      <td>231617</td>
      <td>Signed, Sealed, Delivered</td>
      <td>[date, loveatfirstsight, narration, investigat...</td>
      <td>["Signed,, Sealed,, Delivered", introduces, a,...</td>
      <td>[EricMabius, KristinBooth, CrystalLowe]</td>
      <td>[ScottSmith]</td>
    </tr>
    <tr>
      <th>4807</th>
      <td>[]</td>
      <td>126186</td>
      <td>Shanghai Calling</td>
      <td>[]</td>
      <td>[When, ambitious, New, York, attorney, Sam, is...</td>
      <td>[DanielHenney, ElizaCoupe, BillPaxton]</td>
      <td>[DanielHsia]</td>
    </tr>
    <tr>
      <th>4808</th>
      <td>[Documentary]</td>
      <td>25975</td>
      <td>My Date with Drew</td>
      <td>[obsession, camcorder, crush, dreamgirl]</td>
      <td>[Ever, since, the, second, grade, when, he, fi...</td>
      <td>[DrewBarrymore, BrianHerzlinger, CoreyFeldman]</td>
      <td>[BrianHerzlinger]</td>
    </tr>
  </tbody>
</table>
<p>4806 rows × 7 columns</p>
</div>




```python
movies["tags"] = movies["overview"]+movies["genres"]+movies["crew"]+movies["keywords"]+movies["cast"]
```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\1203031070.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      movies["tags"] = movies["overview"]+movies["genres"]+movies["crew"]+movies["keywords"]+movies["cast"]
    


```python
new_df = movies[["id","title","tags"]]
new_df
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>id</th>
      <th>title</th>
      <th>tags</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>19995</td>
      <td>Avatar</td>
      <td>[In, the, 22nd, century,, a, paraplegic, Marin...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>285</td>
      <td>Pirates of the Caribbean: At World's End</td>
      <td>[Captain, Barbossa,, long, believed, to, be, d...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>206647</td>
      <td>Spectre</td>
      <td>[A, cryptic, message, from, Bond’s, past, send...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>49026</td>
      <td>The Dark Knight Rises</td>
      <td>[Following, the, death, of, District, Attorney...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>49529</td>
      <td>John Carter</td>
      <td>[John, Carter, is, a, war-weary,, former, mili...</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>4804</th>
      <td>9367</td>
      <td>El Mariachi</td>
      <td>[El, Mariachi, just, wants, to, play, his, gui...</td>
    </tr>
    <tr>
      <th>4805</th>
      <td>72766</td>
      <td>Newlyweds</td>
      <td>[A, newlywed, couple's, honeymoon, is, upended...</td>
    </tr>
    <tr>
      <th>4806</th>
      <td>231617</td>
      <td>Signed, Sealed, Delivered</td>
      <td>["Signed,, Sealed,, Delivered", introduces, a,...</td>
    </tr>
    <tr>
      <th>4807</th>
      <td>126186</td>
      <td>Shanghai Calling</td>
      <td>[When, ambitious, New, York, attorney, Sam, is...</td>
    </tr>
    <tr>
      <th>4808</th>
      <td>25975</td>
      <td>My Date with Drew</td>
      <td>[Ever, since, the, second, grade, when, he, fi...</td>
    </tr>
  </tbody>
</table>
<p>4806 rows × 3 columns</p>
</div>




```python
new_df['tags'] = new_df['tags'].apply(lambda x:" ".join(x))

```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\1425802617.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      new_df['tags'] = new_df['tags'].apply(lambda x:" ".join(x))
    


```python
new_df['tags'] = new_df['tags'].apply(lambda x : x.lower())
new_df['tags'] 
```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\4241490234.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      new_df['tags'] = new_df['tags'].apply(lambda x : x.lower())
    




    0       in the 22nd century, a paraplegic marine is di...
    1       captain barbossa, long believed to be dead, ha...
    2       a cryptic message from bond’s past sends him o...
    3       following the death of district attorney harve...
    4       john carter is a war-weary, former military ca...
                                  ...                        
    4804    el mariachi just wants to play his guitar and ...
    4805    a newlywed couple's honeymoon is upended by th...
    4806    "signed, sealed, delivered" introduces a dedic...
    4807    when ambitious new york attorney sam is sent t...
    4808    ever since the second grade when he first saw ...
    Name: tags, Length: 4806, dtype: object



**TEXT VECTORIZATION**


```python
# convert each movie into vector to find ralated movie

from sklearn.feature_extraction.text import CountVectorizer
cv = CountVectorizer(max_features= 5000,stop_words="english")
```


```python
vectors = cv.fit_transform(new_df["tags"]).toarray()
vectors 
```




    array([[0, 0, 0, ..., 0, 0, 0],
           [0, 0, 0, ..., 0, 0, 0],
           [0, 0, 0, ..., 0, 0, 0],
           ...,
           [0, 0, 0, ..., 0, 0, 0],
           [0, 0, 0, ..., 0, 0, 0],
           [0, 0, 0, ..., 0, 0, 0]], dtype=int64)




```python
cv.get_feature_names_out()[:100]
```




    array(['000', '007', '10', '100', '11', '12', '13', '14', '15', '16',
           '17', '17th', '18', '18th', '18thcenturi', '19', '1910', '1920',
           '1930', '1940', '1944', '1950', '1950s', '1960', '1960s', '1970',
           '1970s', '1971', '1974', '1976', '1980', '1985', '1990', '1999',
           '19th', '19thcenturi', '20', '200', '2003', '2009', '20th', '21st',
           '23', '24', '25', '30', '300', '3d', '40', '50', '500', '60', '70',
           '80', 'aaron', 'aaroneckhart', 'abandon', 'abduct',
           'abigailbreslin', 'abil', 'abl', 'aboard', 'abov', 'abus',
           'academ', 'academi', 'accept', 'access', 'accid', 'accident',
           'acclaim', 'accompani', 'accomplish', 'account', 'accus', 'ace',
           'achiev', 'acquaint', 'act', 'action', 'actionhero', 'activ',
           'activist', 'activities', 'actor', 'actress', 'actual', 'ad',
           'adam', 'adamsandl', 'adamshankman', 'adapt', 'add', 'addict',
           'adjust', 'admir', 'admit', 'adolesc', 'adopt', 'ador'],
          dtype=object)




```python
from nltk.stem import PorterStemmer
ps = PorterStemmer()
```


```python
def stem1(text):
    y=[]
    for i in text.split():
        y.append(ps.stem(i))
    return " ".join(y)
```


```python
new_df['tags'][0] 
```




    'in the 22nd century, a parapleg marin is dispatch to the moon pandora on a uniqu mission, but becom torn between follow order and protect an alien civilization. action adventur fantasi sciencefict jamescameron cultureclash futur spacewar spacecoloni societi spacetravel futurist romanc space alien tribe alienplanet cgi marin soldier battl loveaffair antiwar powerrel mindandsoul 3d samworthington zoesaldana sigourneyweav'




```python
new_df['tags']=new_df['tags'].apply(stem1)
```

    C:\Users\asus\AppData\Local\Temp\ipykernel_9968\1331118486.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      new_df['tags']=new_df['tags'].apply(stem1)
    


```python
# distance from each movie with other 4806 movies
#give similar movies
from sklearn.metrics.pairwise import cosine_similarity
similarity = cosine_similarity(vectors)  
```


```python
sorted(enumerate(similarity[0]),key = lambda x:x[1],reverse = True)
```




    [(0, 1.0000000000000002),
     (1214, 0.28676966733820225),
     (2405, 0.26901379342448517),
     (3728, 0.2605130246476754),
     (507, 0.255608593705383),
     (539, 0.25038669783359574),
     (582, 0.24511108480187255),
     (1202, 0.24455799402225922),
     (1192, 0.2367785320221084),
     (61, 0.23179316248638276),
     (778, 0.23174488732966075),
     (4046, 0.2278389747471728),
     (1916, 0.2252817784447915),
     (2782, 0.21853668936906193),
     (172, 0.21239769762143662),
     (972, 0.2108663315950723),
     (322, 0.2105263157894737),
     (2329, 0.20443988269091456),
     (3606, 0.20437977982832192),
     (260, 0.20395079136182276),
     (151, 0.2029530274475215),
     (4190, 0.2029530274475215),
     (1440, 0.20277677641345318),
     (74, 0.2024645717996314),
     (1087, 0.2020475485519274),
     (3671, 0.1979082783981174),
     (973, 0.19767387315371682),
     (577, 0.1976738731537168),
     (47, 0.19672236884115843),
     (2969, 0.19252140716412977),
     (942, 0.19134594929397597),
     (495, 0.19088542889273336),
     (1199, 0.19088542889273336),
     (305, 0.19007487139298027),
     (4, 0.1892994097121204),
     (4405, 0.18731716231633883),
     (94, 0.1873171623163388),
     (27, 0.18693292157876878),
     (3325, 0.1860807318911967),
     (1273, 0.18394180184548975),
     (1327, 0.18394180184548975),
     (2997, 0.1813690625275029),
     (3997, 0.18074256993863339),
     (83, 0.17996850826633903),
     (1069, 0.17954621161490197),
     (220, 0.1777046633277277),
     (184, 0.177343107178349),
     (1319, 0.17699808135119718),
     (168, 0.17521916101261562),
     (2200, 0.17521916101261562),
     (4336, 0.17521916101261562),
     (931, 0.1748149640244195),
     (36, 0.17316974359835272),
     (373, 0.17292861596651865),
     (300, 0.1711905958155815),
     (3536, 0.1711905958155815),
     (3160, 0.17040572913692198),
     (1978, 0.16943474841747155),
     (661, 0.1675415633166782),
     (529, 0.16742770563222897),
     (1827, 0.16742770563222897),
     (91, 0.16692446522239718),
     (41, 0.16563698349810535),
     (67, 0.16452254913212452),
     (150, 0.16426202236672155),
     (1533, 0.16222142113076254),
     (342, 0.16122923187750418),
     (595, 0.16059101370939324),
     (31, 0.15907119074394446),
     (2511, 0.15907119074394446),
     (1176, 0.15789473684210528),
     (4008, 0.15737789507292674),
     (2727, 0.15609763526361567),
     (149, 0.15511334686589626),
     (838, 0.1540171257313038),
     (26, 0.15389675281277312),
     (187, 0.15389675281277312),
     (1379, 0.152008377581442),
     (111, 0.15018785229652767),
     (1342, 0.15018785229652767),
     (311, 0.15018785229652765),
     (52, 0.14843120879858804),
     (513, 0.14843120879858804),
     (2071, 0.14808721943977307),
     (7, 0.14673479641335554),
     (2756, 0.14659886790209342),
     (127, 0.14601068654819693),
     (579, 0.14567913668701626),
     (581, 0.14567913668701626),
     (108, 0.14509525002200235),
     (1295, 0.14509525002200235),
     (466, 0.14509525002200233),
     (1392, 0.14421498760030763),
     (1475, 0.1442149876003076),
     (1353, 0.14350946197048198),
     (1934, 0.14350946197048198),
     (275, 0.1433848336691011),
     (294, 0.1433848336691011),
     (3352, 0.1433848336691011),
     (1054, 0.1419745572840903),
     (1271, 0.1419745572840903),
     (490, 0.14159846508095775),
     (1484, 0.14159846508095775),
     (413, 0.1411956236812263),
     (461, 0.1411956236812263),
     (568, 0.1411956236812263),
     (2492, 0.1411956236812263),
     (95, 0.14048787173725413),
     (17, 0.13977653617040256),
     (46, 0.1391037210186643),
     (3407, 0.1391037210186643),
     (1961, 0.13872950617564817),
     (56, 0.13834289277321493),
     (249, 0.13834289277321493),
     (1325, 0.13834289277321493),
     (3779, 0.13834289277321493),
     (72, 0.13710212427677043),
     (843, 0.13710212427677043),
     (859, 0.13710212427677043),
     (2165, 0.13710212427677043),
     (4538, 0.13629325512727639),
     (476, 0.13530201829834768),
     (505, 0.13530201829834768),
     (668, 0.13530201829834768),
     (935, 0.13530201829834768),
     (3980, 0.13530201829834768),
     (1804, 0.13518451760896877),
     (4348, 0.13497638119975428),
     (1320, 0.13476498501489081),
     (158, 0.13369695534647594),
     (502, 0.13369695534647594),
     (777, 0.13369695534647594),
     (126, 0.13334518676566626),
     (1556, 0.13334518676566626),
     (1369, 0.1324532357065044),
     (2374, 0.1324532357065044),
     (2580, 0.1324532357065044),
     (4077, 0.13157894736842107),
     (2129, 0.13124359177794215),
     (1013, 0.12988108336653278),
     (2177, 0.12988108336653278),
     (3620, 0.12988108336653278),
     (134, 0.12977713690461004),
     (368, 0.12977713690461004),
     (1770, 0.12977713690461004),
     (2869, 0.12892051277806202),
     (14, 0.12824729401064427),
     (138, 0.12824729401064427),
     (369, 0.12824729401064427),
     (1084, 0.12824729401064427),
     (2682, 0.12824729401064427),
     (4228, 0.12824729401064427),
     (487, 0.12725695259515557),
     (773, 0.12725695259515557),
     (2968, 0.12725695259515557),
     (937, 0.126673647984535),
     (1737, 0.12565617248750865),
     (2476, 0.12565617248750865),
     (166, 0.12515654358043973),
     (754, 0.12515654358043973),
     (2446, 0.12515654358043973),
     (3626, 0.12515654358043973),
     (483, 0.12487810821089254),
     (1094, 0.12487810821089254),
     (1156, 0.12487810821089254),
     (2648, 0.12487810821089254),
     (102, 0.12462194771917919),
     (84, 0.12361284651454937),
     (208, 0.12262786789699316),
     (3374, 0.12262786789699316),
     (1874, 0.12262786789699313),
     (438, 0.12227899701112963),
     (557, 0.12227899701112963),
     (1297, 0.12227899701112963),
     (2327, 0.12166606584807191),
     (2670, 0.12166606584807191),
     (3081, 0.12166606584807191),
     (139, 0.12072654548783007),
     (68, 0.1204950466257556),
     (781, 0.1204950466257556),
     (1002, 0.1204950466257556),
     (1272, 0.1204950466257556),
     (1654, 0.1204950466257556),
     (1000, 0.11980845957463077),
     (549, 0.11959121830873498),
     (870, 0.11959121830873498),
     (900, 0.11959121830873498),
     (3233, 0.11959121830873498),
     (1045, 0.11846977555181847),
     (1829, 0.11846977555181847),
     (2056, 0.11846977555181847),
     (2737, 0.11846977555181847),
     (4673, 0.11846977555181847),
     (3719, 0.11803342130469506),
     (1669, 0.11803342130469505),
     (1711, 0.11803342130469505),
     (2785, 0.11803342130469505),
     (3998, 0.11803342130469505),
     (160, 0.11712303424679457),
     (182, 0.11707322644771176),
     (278, 0.11707322644771176),
     (454, 0.11707322644771176),
     (1613, 0.11707322644771176),
     (2280, 0.11707322644771176),
     (28, 0.116543309349613),
     (122, 0.116543309349613),
     (422, 0.116543309349613),
     (678, 0.116543309349613),
     (589, 0.1163350101494222),
     (2543, 0.11587244366483038),
     (1493, 0.11551284429847784),
     (3210, 0.11506355109724453),
     (189, 0.1147078669352809),
     (1218, 0.1147078669352809),
     (236, 0.11470786693528087),
     (1299, 0.11470786693528087),
     (85, 0.1141270638770543),
     (432, 0.11357771260606365),
     (1414, 0.11357771260606365),
     (50, 0.11295649894498103),
     (1612, 0.11295649894498103),
     (123, 0.1124803176664619),
     (420, 0.1124803176664619),
     (536, 0.1124803176664619),
     (889, 0.11243619908556624),
     (3145, 0.11239029738980327),
     (256, 0.11164843913471803),
     (808, 0.11164843913471803),
     (1346, 0.11164843913471803),
     (1571, 0.11164843913471803),
     (2368, 0.11141412945539662),
     (3307, 0.11141412945539662),
     (1508, 0.11141412945539661),
     (87, 0.11128297681493143),
     (121, 0.11128297681493143),
     (232, 0.11128297681493143),
     (4468, 0.11128297681493143),
     (206, 0.11092107999698035),
     (238, 0.11092107999698035),
     (228, 0.11037769642208699),
     (81, 0.11020775375559676),
     (1570, 0.11020775375559674),
     (3426, 0.10968169942141637),
     (21, 0.10968169942141635),
     (449, 0.10968169942141635),
     (1029, 0.10968169942141635),
     (1941, 0.10968169942141635),
     (2144, 0.10968169942141635),
     (3006, 0.10968169942141635),
     (692, 0.10936965981495178),
     (200, 0.10882143751650175),
     (627, 0.10882143751650175),
     (653, 0.10882143751650175),
     (1520, 0.10882143751650175),
     (307, 0.10876595882948199),
     (5, 0.10838874619051501),
     (740, 0.10838874619051501),
     (3091, 0.10838874619051501),
     (3628, 0.10838874619051501),
     (786, 0.10814761408717502),
     (3496, 0.10814761408717502),
     (4777, 0.10814761408717502),
     (229, 0.1074861545850028),
     (572, 0.10743376064838502),
     (939, 0.1068366854693644),
     (332, 0.106676149412533),
     (472, 0.106676149412533),
     (1235, 0.106676149412533),
     (170, 0.10650358071057624),
     (262, 0.10650358071057624),
     (1164, 0.10619884881071831),
     (1497, 0.10619884881071831),
     (1741, 0.10619884881071831),
     (2157, 0.10619884881071831),
     (2630, 0.10619884881071831),
     (4133, 0.10619884881071831),
     (467, 0.10559715077387793),
     (541, 0.10559715077387793),
     (1492, 0.10559715077387793),
     (131, 0.10526315789473685),
     (295, 0.10526315789473685),
     (2068, 0.10526315789473685),
     (3338, 0.10526315789473685),
     (2494, 0.10471347707292386),
     (75, 0.10390486669322622),
     (223, 0.10390486669322622),
     (687, 0.10390486669322622),
     (814, 0.10390486669322622),
     (1193, 0.10390486669322622),
     (1767, 0.10390486669322622),
     (2813, 0.10390486669322622),
     (654, 0.10385162309931599),
     (2435, 0.10385162309931599),
     (105, 0.1037571695799112),
     (233, 0.1037571695799112),
     (624, 0.1037571695799112),
     (2319, 0.1037571695799112),
     (2452, 0.1037571695799112),
     (2517, 0.1037571695799112),
     (3053, 0.1037571695799112),
     (3619, 0.1037571695799112),
     (3837, 0.1037571695799112),
     (1451, 0.10301070542879115),
     (10, 0.10259783520851541),
     (1080, 0.10259783520851541),
     (3150, 0.10259783520851541),
     (3632, 0.10259783520851541),
     (3753, 0.10259783520851541),
     (3872, 0.10259783520851541),
     (4095, 0.10259783520851541),
     (2102, 0.10218988991416095),
     (2758, 0.10147651372376076),
     (3659, 0.10147651372376076),
     (3952, 0.10147651372376076),
     (3439, 0.10138838820672659),
     (508, 0.101338918387628),
     (1292, 0.101338918387628),
     (2243, 0.10133891838762799),
     (1401, 0.10060545457319173),
     (1435, 0.10060545457319173),
     (2095, 0.10060545457319173),
     (312, 0.10012523486435178),
     (330, 0.10012523486435178),
     (643, 0.10012523486435178),
     (986, 0.10012523486435178),
     (1035, 0.10012523486435178),
     (1610, 0.10012523486435178),
     (35, 0.09933992677987831),
     (157, 0.09933992677987831),
     (319, 0.09933992677987831),
     (325, 0.09933992677987831),
     (715, 0.09933992677987831),
     (1075, 0.09933992677987831),
     (1278, 0.09933992677987831),
     (1880, 0.09933992677987831),
     (2049, 0.09933992677987831),
     (4016, 0.09933992677987831),
     (4196, 0.09933992677987831),
     (4490, 0.09933992677987831),
     (363, 0.09909250441117726),
     (491, 0.09909250441117726),
     (266, 0.0989541391990587),
     (445, 0.0989541391990587),
     (510, 0.0989541391990587),
     (3618, 0.0989541391990587),
     (3781, 0.0989541391990587),
     (3933, 0.0989541391990587),
     (1771, 0.09836118442057921),
     (410, 0.0978231976089037),
     (480, 0.0978231976089037),
     (535, 0.0978231976089037),
     (898, 0.0978231976089037),
     (1107, 0.0978231976089037),
     (1397, 0.0978231976089037),
     (1819, 0.0978231976089037),
     (2249, 0.0978231976089037),
     (33, 0.09733285267845754),
     (148, 0.09733285267845754),
     (263, 0.09733285267845754),
     (878, 0.09733285267845754),
     (1154, 0.09733285267845754),
     (1723, 0.09733285267845754),
     (1938, 0.09733285267845754),
     (2783, 0.09733285267845754),
     (4254, 0.09733285267845754),
     (4403, 0.09733285267845754),
     (4472, 0.09733285267845754),
     (9, 0.0967301666813349),
     (334, 0.0967301666813349),
     (371, 0.09567297464698798),
     (412, 0.09567297464698798),
     (2237, 0.09567297464698798),
     (2552, 0.09567297464698798),
     (4545, 0.09558988911273408),
     (362, 0.09544271444636668),
     (791, 0.09544271444636668),
     (1569, 0.09544271444636668),
     (2558, 0.09544271444636668),
     (4201, 0.09544271444636668),
     (18, 0.09493290614465533),
     (11, 0.09464970485606021),
     (587, 0.09464970485606021),
     (660, 0.09365858115816941),
     (920, 0.09365858115816941),
     (978, 0.09365858115816941),
     (1274, 0.09365858115816941),
     (1355, 0.09365858115816941),
     (1470, 0.09365858115816941),
     (1682, 0.09365858115816941),
     (1688, 0.09365858115816941),
     (1717, 0.09365858115816941),
     (2392, 0.09365858115816941),
     (2484, 0.09365858115816941),
     (2588, 0.09365858115816941),
     (2641, 0.09365858115816941),
     (2646, 0.09365858115816941),
     (2816, 0.09365858115816941),
     (3535, 0.09365858115816941),
     (3718, 0.09365858115816941),
     (4331, 0.09365858115816941),
     (4502, 0.09365858115816941),
     (301, 0.09365858115816939),
     (129, 0.09269795493186431),
     (243, 0.09269795493186431),
     (279, 0.09269795493186431),
     (473, 0.09269795493186431),
     (596, 0.09269795493186431),
     (813, 0.09269795493186431),
     (1442, 0.09269795493186431),
     (1697, 0.09269795493186431),
     (3405, 0.09269795493186431),
     (785, 0.09243423333081695),
     (219, 0.09197090092274487),
     (244, 0.09197090092274487),
     (511, 0.09197090092274487),
     (1752, 0.09197090092274487),
     (2089, 0.09197090092274487),
     (2647, 0.09197090092274487),
     (3734, 0.09197090092274487),
     (230, 0.09183979479633063),
     (799, 0.09183979479633063),
     (239, 0.09125667909262308),
     (2566, 0.09125667909262308),
     (43, 0.09086217008485092),
     (602, 0.09086217008485092),
     (995, 0.09086217008485092),
     (1231, 0.09086217008485092),
     (1842, 0.09086217008485092),
     (3879, 0.09086217008485092),
     (12, 0.09037128496931669),
     (88, 0.09037128496931669),
     (167, 0.09037128496931669),
     (356, 0.09037128496931669),
     (400, 0.09037128496931669),
     (1304, 0.09037128496931669),
     (1476, 0.09037128496931669),
     (2247, 0.09037128496931669),
     (2955, 0.09037128496931669),
     (331, 0.08998425413316952),
     (2359, 0.08998425413316952),
     (2792, 0.08998425413316952),
     (2852, 0.08998425413316952),
     (3387, 0.08998425413316952),
     (3441, 0.08998425413316952),
     (3460, 0.08998425413316952),
     (4343, 0.08998425413316952),
     (4353, 0.08998425413316952),
     (274, 0.08977310580745099),
     (1902, 0.0891313035643173),
     (2111, 0.08903057122447033),
     (292, 0.08885233166386385),
     (564, 0.08885233166386385),
     (1025, 0.08885233166386385),
     (2656, 0.08885233166386385),
     (2864, 0.08885233166386385),
     (3320, 0.08885233166386385),
     (169, 0.08830215713766959),
     (270, 0.08830215713766959),
     (618, 0.08830215713766959),
     (1779, 0.08830215713766959),
     (2105, 0.08830215713766959),
     (2709, 0.08830215713766959),
     (2736, 0.08830215713766959),
     (3551, 0.08830215713766959),
     (479, 0.08797691788472335),
     (752, 0.08749572785196143),
     (1828, 0.08749572785196143),
     (2444, 0.08746392856766495),
     (23, 0.08740748201220976),
     (141, 0.08740748201220976),
     (389, 0.08740748201220976),
     (745, 0.08740748201220976),
     (794, 0.08740748201220976),
     (960, 0.08740748201220976),
     (1247, 0.08740748201220976),
     (1257, 0.08740748201220976),
     (3446, 0.08740748201220976),
     (3447, 0.08740748201220976),
     (143, 0.08671099695241201),
     (199, 0.08671099695241201),
     (827, 0.08671099695241201),
     (1526, 0.08671099695241201),
     (2876, 0.08671099695241201),
     (3554, 0.08671099695241201),
     (4516, 0.08671099695241201),
     (4587, 0.08671099695241201),
     (2, 0.08603090020146065),
     (457, 0.08603090020146065),
     (775, 0.08603090020146065),
     (1374, 0.08603090020146065),
     (2579, 0.08603090020146065),
     (3133, 0.08603090020146065),
     (4754, 0.08603090020146065),
     (234, 0.08594700851870801),
     (1017, 0.08594700851870801),
     (2350, 0.08594700851870801),
     (32, 0.08520286456846099),
     (217, 0.08520286456846099),
     (142, 0.08471737420873576),
     (894, 0.08471737420873576),
     (1095, 0.08471737420873576),
     (1140, 0.08471737420873576),
     (1585, 0.08471737420873576),
     (2300, 0.08471737420873576),
     (4560, 0.08471737420873576),
     (48, 0.08447772061910234),
     (190, 0.08447772061910234),
     (1303, 0.08447772061910234),
     (1635, 0.08447772061910234),
     (2966, 0.08447772061910234),
     (62, 0.0837707816583391),
     (381, 0.0837707816583391),
     (534, 0.0837707816583391),
     (1694, 0.0837707816583391),
     (3178, 0.0837707816583391),
     (3216, 0.0837707816583391),
     (3976, 0.0837707816583391),
     (4737, 0.0837707816583391),
     (1, 0.08346223261119858),
     (152, 0.08346223261119858),
     (203, 0.08346223261119858),
     (315, 0.08346223261119858),
     (547, 0.08346223261119858),
     (1684, 0.08346223261119858),
     (2124, 0.08346223261119858),
     (2382, 0.08321783316232578),
     (19, 0.0830812984794528),
     (403, 0.0830812984794528),
     (3903, 0.0830812984794528),
     (45, 0.08240856434303293),
     (2199, 0.08240856434303293),
     (39, 0.08226127456606226),
     (227, 0.08226127456606226),
     (341, 0.08226127456606226),
     (626, 0.08226127456606226),
     (787, 0.08226127456606226),
     (1205, 0.08226127456606226),
     (1745, 0.08226127456606226),
     (2163, 0.08226127456606226),
     (2657, 0.08226127456606226),
     (3138, 0.08226127456606226),
     (3299, 0.08226127456606226),
     (3468, 0.08226127456606226),
     (63, 0.08175191193132876),
     (501, 0.08175191193132876),
     (38, 0.08111071056538127),
     (242, 0.08111071056538127),
     (245, 0.08111071056538127),
     (306, 0.08111071056538127),
     (584, 0.08111071056538127),
     (812, 0.08111071056538127),
     (866, 0.08111071056538127),
     (901, 0.08111071056538127),
     (1267, 0.08111071056538127),
     (1515, 0.08111071056538127),
     (1660, 0.08111071056538127),
     (2335, 0.08111071056538127),
     (2640, 0.08111071056538127),
     (2667, 0.08111071056538127),
     (2861, 0.08111071056538127),
     (2873, 0.08111071056538127),
     (3525, 0.08111071056538127),
     (3924, 0.08111071056538127),
     (4492, 0.08111071056538127),
     (4568, 0.08111071056538127),
     (4626, 0.08111071056538127),
     (4641, 0.08111071056538127),
     (4654, 0.08111071056538127),
     (4657, 0.08111071056538127),
     (51, 0.08048436365855338),
     (164, 0.08000711205939975),
     (854, 0.08000711205939975),
     (899, 0.08000711205939975),
     (1323, 0.08000711205939975),
     (1743, 0.08000711205939975),
     (2679, 0.08000711205939975),
     (3762, 0.08000711205939975),
     (3814, 0.08000711205939975),
     (3849, 0.08000711205939975),
     (486, 0.07992075789278004),
     (103, 0.07987230638308718),
     (222, 0.07987230638308718),
     (1530, 0.07987230638308718),
     (2788, 0.07987230638308718),
     (4506, 0.07987230638308718),
     (1894, 0.0792740035289418),
     (16, 0.07894736842105264),
     (37, 0.07894736842105264),
     (241, 0.07894736842105264),
     (329, 0.07894736842105264),
     (1078, 0.07894736842105264),
     (1159, 0.07894736842105264),
     (2291, 0.07894736842105264),
     (3231, 0.07894736842105264),
     (4316, 0.07894736842105264),
     (193, 0.07878168645790681),
     (153, 0.07868894753646337),
     (776, 0.07868894753646337),
     (1043, 0.07868894753646337),
     (1824, 0.07868894753646337),
     (1922, 0.07868894753646337),
     (3726, 0.07868894753646337),
     (3830, 0.07868894753646337),
     (4279, 0.07868894753646337),
     (4473, 0.07868894753646337),
     (125, 0.07843304784240032),
     (286, 0.0781166566864507),
     (1655, 0.0781166566864507),
     (174, 0.07792865001991967),
     (402, 0.07792865001991967),
     (922, 0.07792865001991967),
     (1111, 0.07792865001991967),
     (2936, 0.07792865001991967),
     (3026, 0.07792865001991967),
     (3089, 0.07792865001991967),
     (3100, 0.07792865001991967),
     (3162, 0.07792865001991967),
     (4341, 0.07792865001991967),
     (1920, 0.07755667343294813),
     (3558, 0.07755667343294813),
     (1280, 0.0770085628656519),
     (40, 0.07694837640638656),
     (96, 0.07694837640638656),
     (101, 0.07694837640638656),
     (112, 0.07694837640638656),
     (207, 0.07694837640638656),
     (632, 0.07694837640638656),
     (737, 0.07694837640638656),
     (1287, 0.07694837640638656),
     (2215, 0.07694837640638656),
     (4266, 0.07694837640638656),
     (4624, 0.07694837640638656),
     (850, 0.07647191129018727),
     (1003, 0.07647191129018727),
     (1137, 0.07647191129018727),
     (1252, 0.07647191129018727),
     (1617, 0.07647191129018727),
     (2161, 0.07647191129018727),
     (2270, 0.07647191129018727),
     (2708, 0.07647191129018727),
     (3428, 0.07647191129018727),
     (4163, 0.07647191129018727),
     (70, 0.076004188790721),
     (82, 0.076004188790721),
     (235, 0.076004188790721),
     (349, 0.076004188790721),
     (492, 0.076004188790721),
     (1288, 0.076004188790721),
     (1519, 0.076004188790721),
     (2445, 0.076004188790721),
     (2914, 0.076004188790721),
     (4558, 0.076004188790721),
     (246, 0.07594632491572426),
     (2001, 0.07543142864047142),
     (3329, 0.07530940414109724),
     (98, 0.07509392614826384),
     (210, 0.07509392614826384),
     (361, 0.07509392614826384),
     (365, 0.07509392614826384),
     (503, 0.07509392614826384),
     (540, 0.07509392614826384),
     (680, 0.07509392614826384),
     (1007, 0.07509392614826384),
     (1291, 0.07509392614826384),
     (2159, 0.07509392614826384),
     (4043, 0.07509392614826384),
     (4203, 0.07509392614826384),
     (2252, 0.07492686492653551),
     (205, 0.07443229275647868),
     (800, 0.07443229275647868),
     (993, 0.07443229275647868),
     (1321, 0.07443229275647868),
     (1517, 0.07443229275647868),
     (1766, 0.07443229275647868),
     (2322, 0.07443229275647868),
     (2547, 0.07443229275647868),
     (2797, 0.07443229275647868),
     (3067, 0.07443229275647868),
     (3115, 0.07443229275647868),
     (3124, 0.07443229275647868),
     (4009, 0.07443229275647868),
     (4412, 0.07443229275647868),
     (4542, 0.07443229275647868),
     (634, 0.07421560439929402),
     (885, 0.07421560439929402),
     (1068, 0.07421560439929402),
     (2391, 0.07421560439929402),
     (3699, 0.07421560439929402),
     (1986, 0.07394738666465357),
     (2186, 0.07394738666465357),
     (3429, 0.07394738666465357),
     (3, 0.0734718358370645),
     (1483, 0.0734718358370645),
     (71, 0.07336739820667779),
     (908, 0.07336739820667779),
     (1619, 0.07336739820667779),
     (2017, 0.07336739820667779),
     (3020, 0.07336739820667779),
     (3283, 0.07336739820667779),
     (3803, 0.07336739820667779),
     (1363, 0.07336739820667777),
     (2052, 0.07336739820667777),
     (728, 0.07254762501100118),
     (833, 0.07254762501100118),
     (977, 0.07254762501100118),
     (1761, 0.07254762501100118),
     (1992, 0.07254762501100118),
     (2986, 0.07254762501100118),
     (3253, 0.07254762501100118),
     (3353, 0.07254762501100118),
     (4640, 0.07254762501100118),
     (59, 0.07254762501100116),
     (179, 0.07254762501100116),
     (1485, 0.07254762501100116),
     (1651, 0.07254762501100116),
     (2110, 0.07254762501100116),
     (2208, 0.07254762501100116),
     (2293, 0.07254762501100116),
     (2313, 0.07254762501100116),
     (2377, 0.07254762501100116),
     (2475, 0.07254762501100116),
     (2768, 0.07254762501100116),
     (3070, 0.07254762501100116),
     (3101, 0.07254762501100116),
     (3153, 0.07254762501100116),
     (3481, 0.07254762501100116),
     (3714, 0.07254762501100116),
     (3974, 0.07254762501100116),
     (4431, 0.07254762501100116),
     (4443, 0.07254762501100116),
     (790, 0.07209840939145001),
     (1955, 0.07209840939145001),
     (76, 0.07175473098524099),
     (784, 0.07175473098524099),
     (932, 0.07175473098524099),
     (933, 0.07175473098524099),
     (1166, 0.07175473098524099),
     (1879, 0.07175473098524099),
     (2697, 0.07175473098524099),
     (2848, 0.07175473098524099),
     (2901, 0.07175473098524099),
     (3303, 0.07175473098524099),
     (3421, 0.07175473098524099),
     (3462, 0.07175473098524099),
     (4081, 0.07175473098524099),
     (86, 0.07098727864204515),
     (93, 0.07098727864204515),
     (175, 0.07098727864204515),
     (271, 0.07098727864204515),
     (543, 0.07098727864204515),
     (674, 0.07098727864204515),
     (1143, 0.07098727864204515),
     (1338, 0.07098727864204515),
     (2827, 0.07098727864204515),
     (3204, 0.07098727864204515),
     (3609, 0.07098727864204515),
     (4483, 0.07098727864204515),
     (1238, 0.07079923254047887),
     (1406, 0.07079923254047887),
     (2441, 0.07079923254047887),
     (2759, 0.07079923254047887),
     (2850, 0.07079923254047887),
     (3221, 0.07079923254047887),
     (4638, 0.07079923254047887),
     (55, 0.07038153430777869),
     (183, 0.07038153430777869),
     (1628, 0.07024393586862707),
     (1843, 0.07024393586862707),
     (3483, 0.07024393586862707),
     (97, 0.06952346619889824),
     (254, 0.06952346619889824),
     (302, 0.06952346619889824),
     (782, 0.06952346619889824),
     (1144, 0.06952346619889824),
     (1453, 0.06952346619889824),
     (2099, 0.06952346619889824),
     (3298, 0.06952346619889824),
     (3905, 0.06952346619889824),
     (4178, 0.06952346619889824),
     (336, 0.06917144638660747),
     (1733, 0.06917144638660747),
     (2529, 0.06917144638660747),
     (3889, 0.06917144638660747),
     (4290, 0.06917144638660747),
     (419, 0.06882472016116853),
     (600, 0.06882472016116853),
     (1276, 0.06882472016116853),
     (1998, 0.06882472016116853),
     (2014, 0.06882472016116853),
     (2205, 0.06882472016116853),
     (2239, 0.06882472016116853),
     (665, 0.06814662756363819),
     (671, 0.06814662756363819),
     (704, 0.06814662756363819),
     (732, 0.06814662756363819),
     (1534, 0.06814662756363819),
     (2031, 0.06814662756363819),
     (3018, 0.06814662756363819),
     (3308, 0.06814662756363819),
     (3586, 0.06814662756363819),
     (4121, 0.06814662756363819),
     (4392, 0.06814662756363819),
     (100, 0.06765100914917384),
     (209, 0.06765100914917384),
     (308, 0.06765100914917384),
     (498, 0.06765100914917384),
     (537, 0.06765100914917384),
     (570, 0.06765100914917384),
     (1290, 0.06765100914917384),
     (1462, 0.06765100914917384),
     (1856, 0.06765100914917384),
     (2214, 0.06765100914917384),
     (2431, 0.06765100914917384),
     (2618, 0.06765100914917384),
     (2660, 0.06765100914917384),
     (2739, 0.06765100914917384),
     (3396, 0.06765100914917384),
     (3674, 0.06765100914917384),
     (4214, 0.06765100914917384),
     (58, 0.06748819059987714),
     (124, 0.06748819059987714),
     (1441, 0.06748819059987714),
     (2301, 0.06748819059987714),
     (3223, 0.06748819059987714),
     (3908, 0.06748819059987714),
     (1630, 0.0672863110252489),
     (30, 0.06684847767323797),
     (734, 0.06684847767323797),
     (735, 0.06684847767323797),
     (3877, 0.06684847767323797),
     (488, 0.06657426652986062),
     (22, 0.0662266178532522),
     (237, 0.0662266178532522),
     (604, 0.0662266178532522),
     (695, 0.0662266178532522),
     (1083, 0.0662266178532522),
     (1169, 0.0662266178532522),
     (1377, 0.0662266178532522),
     (2246, 0.0662266178532522),
     (2255, 0.0662266178532522),
     (2888, 0.0662266178532522),
     (2974, 0.0662266178532522),
     (3239, 0.0662266178532522),
     (3410, 0.0662266178532522),
     (3992, 0.0662266178532522),
     (4059, 0.0662266178532522),
     (4351, 0.0662266178532522),
     (212, 0.06622661785325219),
     (215, 0.06622661785325219),
     (635, 0.06622661785325219),
     (1016, 0.06622661785325219),
     (1085, 0.06622661785325219),
     (1119, 0.06622661785325219),
     (1428, 0.06622661785325219),
     (2298, 0.06622661785325219),
     (2316, 0.06622661785325219),
     (2653, 0.06622661785325219),
     (304, 0.06578947368421054),
     (1173, 0.06562179588897107),
     (1999, 0.06562179588897107),
     (2131, 0.06562179588897107),
     (2400, 0.06562179588897107),
     (2592, 0.06562179588897107),
     (3388, 0.06562179588897107),
     (3633, 0.06562179588897107),
     (4017, 0.06554735253444621),
     (2828, 0.06521546507260247),
     (29, 0.065033247714309),
     (281, 0.065033247714309),
     (1527, 0.065033247714309),
     (2048, 0.065033247714309),
     (3820, 0.065033247714309),
     (109, 0.06488856845230502),
     (216, 0.06488856845230502),
     (267, 0.06488856845230502),
     (621, 0.06488856845230502),
     (744, 0.06488856845230502),
     (1066, 0.06488856845230502),
     (1074, 0.06488856845230502),
     (1434, 0.06488856845230502),
     (1482, 0.06488856845230502),
     (2264, 0.06488856845230502),
     (2266, 0.06488856845230502),
     (2305, 0.06488856845230502),
     (2575, 0.06488856845230502),
     (2711, 0.06488856845230502),
     (2880, 0.06488856845230502),
     (3179, 0.06488856845230502),
     (3372, 0.06488856845230502),
     (3570, 0.06488856845230502),
     (3899, 0.06488856845230502),
     (3927, 0.06488856845230502),
     (4623, 0.06488856845230502),
     (447, 0.06446025638903101),
     (746, 0.06446025638903101),
     (1009, 0.06446025638903101),
     (1844, 0.06446025638903101),
     (3172, 0.06446025638903101),
     (2515, 0.06424925662032356),
     (425, 0.06390214842634574),
     (443, 0.06390214842634574),
     (471, 0.06390214842634574),
     (1975, 0.06390214842634574),
     (2260, 0.06390214842634574),
     (2523, 0.06390214842634574),
     (159, 0.06362847629757779),
     (290, 0.06362847629757779),
     (546, 0.06362847629757779),
     (951, 0.06362847629757779),
     (1260, 0.06362847629757779),
     (1302, 0.06362847629757779),
     (1703, 0.06362847629757779),
     (1850, 0.06362847629757779),
     (1946, 0.06362847629757779),
     (2109, 0.06362847629757779),
     (2224, 0.06362847629757779),
     (3116, 0.06362847629757779),
     (3131, 0.06362847629757779),
     (3251, 0.06362847629757779),
     (3929, 0.06362847629757779),
     (4004, 0.06362847629757779),
     (4271, 0.06362847629757779),
     (4312, 0.06362847629757779),
     (4355, 0.06362847629757779),
     (4704, 0.06362847629757779),
     (612, 0.06335829046432676),
     (1091, 0.06335829046432676),
     (1458, 0.06335829046432676),
     (3342, 0.06335829046432676),
     (3738, 0.06335829046432676),
     (15, 0.06282808624375433),
     (253, 0.06282808624375433),
     (591, 0.06282808624375433),
     (2315, 0.06282808624375433),
     (3296, 0.06282808624375433),
     (3605, 0.06282808624375433),
     (276, 0.06243905410544627),
     (309, 0.06243905410544627),
     (957, 0.06243905410544627),
     (1601, 0.06243905410544627),
     (1602, 0.06243905410544627),
     (1940, 0.06243905410544627),
     (2596, 0.06243905410544627),
     (2946, 0.06243905410544627),
     (3832, 0.06243905410544627),
     (4357, 0.06243905410544627),
     (79, 0.0623109738595896),
     (92, 0.0623109738595896),
     (106, 0.0623109738595896),
     (963, 0.0623109738595896),
     (1189, 0.0623109738595896),
     (1200, 0.0623109738595896),
     (2516, 0.0623109738595896),
     (2886, 0.0623109738595896),
     (1028, 0.06231097385958959),
     (107, 0.061806423257274694),
     (836, 0.061806423257274694),
     (3076, 0.061806423257274694),
     (90, 0.06131393394849658),
     (154, 0.06131393394849658),
     (259, 0.06131393394849658),
     (348, 0.06131393394849658),
     (404, 0.06131393394849658),
     (615, 0.06131393394849658),
     (863, 0.06131393394849658),
     (945, 0.06131393394849658),
     (1145, 0.06131393394849658),
     (1345, 0.06131393394849658),
     (1580, 0.06131393394849658),
     (1603, 0.06131393394849658),
     (2086, 0.06131393394849658),
     (2116, 0.06131393394849658),
     (2123, 0.06131393394849658),
     (2534, 0.06131393394849658),
     (2616, 0.06131393394849658),
     (3238, 0.06131393394849658),
     (3768, 0.06131393394849658),
     (4194, 0.06131393394849658),
     (4320, 0.06131393394849658),
     (4566, 0.06131393394849658),
     (4652, 0.06131393394849658),
     (4664, 0.06131393394849658),
     (375, 0.061313933948496574),
     (733, 0.061313933948496574),
     (768, 0.061313933948496574),
     (1101, 0.061313933948496574),
     (224, 0.060833032924035954),
     (455, 0.060833032924035954),
     (3775, 0.060833032924035954),
     (4789, 0.060833032924035954),
     (1354, 0.060363272743915036),
     (358, 0.0602475233128778),
     (533, 0.0602475233128778),
     (664, 0.0602475233128778),
     (991, 0.0602475233128778),
     (996, 0.0602475233128778),
     (1062, 0.0602475233128778),
     (1090, 0.0602475233128778),
     (1310, 0.0602475233128778),
     (1404, 0.0602475233128778),
     ...]




```python
def recommend(movies):
    # fetch index 
    movie_idx = new_df[new_df["title"] == movies].index[0]
    # distance of perticular movies 
    distance = similarity[movie_idx]
    # top 5 movie recommed
    movie_list = sorted(enumerate(distance),reverse=True,key = lambda x:x[1])[1:6]

    for i in movie_list:
        print(i[0],new_df.iloc[i[0]].title)
        

```


```python
recommend("Avatar")
```

    1214 Aliens vs Predator: Requiem
    2405 Aliens
    3728 Falcon Rising
    507 Independence Day
    539 Titan A.E.
    


```python

```

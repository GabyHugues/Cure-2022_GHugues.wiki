## Research Aim : 
Investigate if the popularity of databases (the number of citations of the database) impacts the availability of databases.

## Research questions: 

1. How many databases have a very high number of citations (more than 100 citations), a medium range number of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations?

**Hypothesis** : Databases with citations between the medium range of 100 to 10 citations will be higher than the number of databases that have very high numbers of citations (>100), low citation numbers (<10), and no citations. 

**Methods** : Distribution of the databases number of citations based on their range number. 

**Potential visualizations**: Boxplot/histogram

2. How many databases with a very high number of citations (more than 100 citations) are old databases (published more than 10 years ago) ?

**Hypothesis** : Databases with recent publish dates will have a higher number of citations (>100) as opposed to old databases (publish dates >10 years ago).

**Methods** : View distribution for databases published 10 years ago based on the number of citations.  

**Potential visualizations**: Histogram 

3. Are databases with a high or medium number of citations less susceptible to be discontinued than databases with a low or no citations?

**Hypothesis** : Databases with a high/medium number of citations are less susceptible to being discontinued compared to databases with low/no citations.

**Methods** : View the number of discontinued databases that have a high number of citations (>100) and medium number of citations (10 to 100) and compare them to the number of discontinued databases that have low number of citations (<10).

**Potential visualizations**: Column/bar

## Dataset description: 

2282 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.


## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- total_citations : Number of citations for the article(s) describing the database
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- last_accessible_year : If the database is not accessible in 2022, date of the last accessible year archived in the wayback machine

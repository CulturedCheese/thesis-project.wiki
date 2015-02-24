1. Aggregate to count of active repos by user by language using the query below: 

"select 
  COUNT(DISTINCT(repository_url)) AS activeReposByLang,
  repository_language,
  actor_attributes_login,
  actor_attributes_location
from [githubarchive:month.201311]
where
    (
      type = 'PushEvent'
      OR type = 'ForkEvent'
      OR type = 'PullRequestEvent'
      OR (type = 'IssuesEvent' AND (payload_action="opened" OR payload_action=="reopened"))
      OR type = 'WatchEvent'
      OR type = 'MemberEvent'
      OR type = 'PublicEvent'
      OR type = 'ReleaseEvent'
    )
    AND repository_language !=''
    AND repository_url != ''
group each by 
  actor_attributes_login,
  repository_language,
  actor_attributes_location;
"

Notes: 
  A. the group EACH by is a bigquery convention when you have a lot of rows you're grouping by. 
  B. I expanded the number of events we're tracking. this did not substantially increase the number of rows in the dataset, signaling that while it may have increased the number of active repos for a given user for a given language, it was unlikely to have added a new user/language combination to the data set. 
  C. The result of this is what was GroupedUsers2 in my initial MySQL results. This bypasses one more of the aggregation steps and puts it on BigQuery, which is clearly a lot faster and better able to store results than MySQL. 


2. Save MySQL placesWithGeo data to a file to upload to BigQuery
SELECT * FROM placesWithGeo
INTO OUTFILE '~/ghLocal/thesis-project/db/placesWithGeoExportForBigQuery.csv'
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'

Notes: this does not export the headers. We need to type those in manually. 

3. Upload placesWithGeo data to BigQuery. We did not end up using this step. 
Note: 
  A. do not try to export the point column. 
  B. inspect the data before uploading: there's some weird newline character in the first row. 
  C. It will spit out a number of errors because things aren't formatted according to expectations. just fix each one as it pops up. 
  D. Do not include headers

4. Export tables from BigQuery to Google Cloud Storage
Notes: filenames must end with a .csv in the box you type in. specifying a csv filetype in the dropdown above the field is not enough. 

5. Download from Cloud Storage

6. Create tables in MySQL database:
sql statement to create the table:
`CREATE TABLE raw_data_import (
  activeReposByLang INT(10),
  repository_language VARCHAR(100),
  actor_attributes_login VARCHAR(255),
  actor_attributes_location VARCHAR(255),
  ID int(10) NOT NULL auto_increment,
PRIMARY KEY (ID));`

command line command to create the table from the sql statement file:
`mysql -u root dbname < path/to/schema.sql`


7. Load data from files into new tables:
`-- this loads our user-aggregated data from BigQuery to raw_data_import
load data infile '~/ghLocal/thesis-project/db2/201311_all_data_grouped_to_user_by_lang.csv' 
into table raw_data_import 
character set latin1 
fields terminated by ',' 
enclosed by '"' 
lines terminated by '\n';`

Notes: MAKE SURE sql_mode is set to blank. 
`SELECT @@GLOBAL.sql_mode;
SELECT @@SESSION.sql_mode;`

If the mode is not blank: 
`SET GLOBAL sql_mode = '';
SET SESSION sql_mode = '';`


4. Aggregate to the country level from the user-entered input string. 
Notes: 
  A. I'll need to copy in my PlacesWithGeo table to map from user string to country. 

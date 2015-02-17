Make requests to the Geonames API using the following format: 

http://ws.geonames.org/countryCode?lat=49.03&lng=10.2&username=climbsrocks

API Limits:
they have an api limit of 2,000 per hour per username, and 30,000 per day per username. 

Use a setInterval as the for loop
  This also has the additional benefit of helping with scoping
  This lets you space out the requests to only one every two seconds, avoiding suspicion and keeping you within the api limits

To iterate through the db, select a single row, but with an offset. 

Full code below: 
  convertLatLongToCountry: function(req,res) {
    var dbErrorObj = {};
    var geoNamesErrorObj = {};
    var successfulRows = {};
    console.log('heard a request to convertLatLongToCountry!');
    var i = 18000;

    var interval = setInterval(function() {
      i++;

      var rowNum = i;
      var sqlQuery = 'SELECT * FROM placesWithGeo ORDER BY ID LIMIT 1 OFFSET ' + rowNum;

      if(i >= 35509) {
        clearInterval(interval);
        console.log('GOT TO THE END OF 35509!!!');
      } else {

        db.query(sqlQuery, function(err, results) {
          if(err) {
            dbErrorObj[rowNum] = 'dbError';
            console.error(err);
          } else {
            var lat = results[0].latitude;
            var long = results[0].longitude;
            var urlString = 'http://ws.geonames.org/countryCode?lat=' + lat + '&lng=' + long + '&username=tinytim';

            http.get(urlString, function(response) {
              // Continuously update stream with data
              var body = '';
              response.on('data', function(d) {
                body += d;
              });
              response.on('end', function() {
                // Data reception is done, do whatever with it!
                body = body.slice(0,2);
                console.log('sliced data from geonames', body);
                var sqlString = 'SELECT * FROM places ORDER BY user_location_count DESC LIMIT 2';
                var updateString = 'UPDATE placesWithGeo SET countryCode= "' + body + '" WHERE ID=' + results[0].ID;
                db.query(updateString);
              });

            });
          }
      });//db.query ends here
      }
    }, 2000);
  }


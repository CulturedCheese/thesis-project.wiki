1. change all angle quotes to straight quotes (this was an issue for someone in Kiev, Ukraine)
2. delete the user whose name is 'constructor'. his name does odd things when used as a property of an object. 
3. Melbourne- is being put in Florida, not Australia
4. Vancouver- being put by Portland, not Canada
5. Earth- being put in Texas. Should probably be changed to No Location
6. Europe- being put in the water outside Europe. should probably be no location.
7. Sao Paolo and Mexico and others are not being character encoded well, so their location is coming through unintelligibly. 
8. This is raw user data, which means- you guessed it!- preventing xss attacks. i just went through and manually deleted anything that looked like javascript. while rocking out to my manual labor music. 
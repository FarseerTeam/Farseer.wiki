echo THIS SCRIPT WILL CREATE A SMALL SUBSET OF THE TEAMS IN THE HARRY POTTER UNIVERSE<br/>
<br/>
echo TO USE - CHANGE THE SERVER URL AS DESIRED AND COPY/PASTE THE ENTIRE FILE CONTENTS TO A CMD WINDOW ON A PC THAT HAS cURL INSTALLED<br/>
<br/>
SET SERVER_URL="http://localhost:9000"<br/>
<br/>
echo DELETING OLD TEAMS<br/>
curl %SERVER_URL%/api/teams -X DELETE<br/>
<br/>
echo DELETING OLD PLAYERS<br/>
curl %SERVER_URL%/api/players -X DELETE<br/>
<br/>
echo CREATING TEAMS<br/>
curl %SERVER_URL%/api/teams -H "Content-Type: application/json" -X POST -d "{\"name\":\"Gryffindor\",\"path\":\"/Gryffindor\"}"<br/>
curl %SERVER_URL%/api/teams -H "Content-Type: application/json" -X POST -d "{\"name\":\"Ravenclaw\",\"path\":\"/Ravenclaw\"}"<br/>
curl %SERVER_URL%/api/teams -H "Content-Type: application/json" -X POST -d "{\"name\":\"Hufflepuff\",\"path\":\"/Hufflepuff\"}"<br/>
curl %SERVER_URL%/api/teams -H "Content-Type: application/json" -X POST -d "{\"name\":\"Slytherin\",\"path\":\"/Slytherin\"}"<br/>
curl %SERVER_URL%/api/teams -H "Content-Type: application/json" -X POST -d "{\"name\":\"Hogwarts\",\"path\":\"/Hogwarts\"}"<br/>
curl %SERVER_URL%/api/teams -H "Content-Type: application/json" -X POST -d "{\"name\":\"Teachers\",\"path\":\"/Hogwarts/Teachers\"}"<br/>
<br/>
echo CREATING PLAYERS<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Harry Potter\",\"email\":\"harry.potter@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Hermione Granger\",\"email\":\"hermione.granger@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Ron Weasley\",\"email\":\"ron.weasley@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Neville Longbottom\",\"email\":\"neville.longbottom@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Penelope Clearwater\",\"email\":\"penelope.clearwater@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Marietta Edgecombe\",\"email\":\"marietta.edgecombe@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Justin Finch-Fletchley\",\"email\":\"justin.finch.fletchley@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Ernie Macmillan\",\"email\":\"ernie.macmillan@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Draco Malfoy\",\"email\":\"draco.malfoy@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Gregory Goyle\",\"email\":\"gregory.goyle@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Pansy Parkinson\",\"email\":\"pansy.parkinson@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Filius Flitwick\",\"email\":\"filius.flitwick@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Rubeus Hagrid\",\"email\":\"rubeus.hagrid@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Gilderoy Lockhart\",\"email\":\"gilderoy.lockhart@gmail.com\"}"<br/>
curl %SERVER_URL%/api/players -H "Content-Type: application/json" -X POST -d "{\"name\":\"Albus Dumbledore\",\"email\":\"albus.dumbledore@gmail.com\"}"<br/>
<br/>
echo ASSIGNING PLAYERS TO TEAMS<br/>
curl %SERVER_URL%/api/players/harry.potter@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Gryffindor\"}"<br/>
curl %SERVER_URL%/api/players/hermione.granger@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Gryffindor\"}"<br/>
curl %SERVER_URL%/api/players/ron.weasley@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Gryffindor\"}"<br/>
curl %SERVER_URL%/api/players/neville.longbottom@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Gryffindor\"}"<br/>
curl %SERVER_URL%/api/players/penelope.clearwater@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Ravenclaw\"}"<br/>
curl %SERVER_URL%/api/players/marietta.edgecombe@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Ravenclaw\"}"<br/>
curl %SERVER_URL%/api/players/justin.finch.fletchley@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Hufflepuff\"}"<br/>
curl %SERVER_URL%/api/players/ernie.macmillan@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Hufflepuff\"}"<br/>
curl %SERVER_URL%/api/players/draco.malfoy@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Slytherin\"}"<br/>
curl %SERVER_URL%/api/players/gregory.goyle@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Slytherin\"}"<br/>
curl %SERVER_URL%/api/players/pansy.parkinson@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Slytherin\"}"<br/>
curl %SERVER_URL%/api/players/filius.flitwick@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Hogwarts/Teachers\"}"<br/>
curl %SERVER_URL%/api/players/rubeus.hagrid@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Hogwarts/Teachers\"}"<br/>
curl %SERVER_URL%/api/players/gilderoy.lockhart@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Hogwarts/Teachers\"}"<br/>
curl %SERVER_URL%/api/players/albus.dumbledore@gmail.com -H "Content-Type: application/json" -X PUT -d "{\"_team\":\"/Hogwarts\"}"<br/>
<br/>
echo done :)<br/>
<br/>
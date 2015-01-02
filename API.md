## Players

    export HOST=https://armored-farseer.herokuapp.com
    -- Read Players

    curl $HOST/api/players/

    -- Create a new Player

    curl -H 'Content-Type: application/json' -X POST -d '{"name":"Pedro","email":"pribeiro@pillartechnology.com"}' $HOST/api/players/

    -- Retrieve one player

    export IDENTIFIER=54a6f7ef676a090000135782
    curl $HOST/api/players/$IDENTIFIER

    -- Update one player

    curl -H 'Content-Type: application/json' -X PUT -d '{"name":"Pedro Ribeiro","email":"pribeiro@pillartechnology.com"}' $HOST/api/players/$IDENTIFIER

    -- Delete on player
    curl -X DELETE $HOST/api/players/$IDENTIFIER

    
List of the data that is submitted to TsunDb in the latest release of Electronic Observer
* Drops data : 
    * Current map
    * Current node
    * Battle rank
    * Difficulty played
    * The ship dropped
    * Is the map cleared or not
    * Enemy comp data
    * HQ level
    * The number of each ships you already have in your base

* Routing :
    * Current map data : 
        * Map ID
        * Map HP
        * Part number
        * Part type
        * Is the map cleared or not
    * Chosen difficulty
    * Your fleets data :
        * Ship data (Level, name, id, shiplock, type, speed, fled)
        * Their equipments (Level, proficiency, slots, expansion slots)
    * Data about the current node : 
        * Node type
        * Number of nodes
        * Node color
        * Items you get from the node
    * Your HQ level
    * Nodes reached so far
    * Your LOS

* Battle data (as of 5.1.4) : 
    * Current map
    * Current node
    * Difficulty played
    * Is the node debuffed ?
    * Is the map cleared ?
    * Was resupply drum used ?
    * Player formation
    * The raw data received from the server (doesn't include the request)
    * Number of nodes on the map (unlocked)
    * API name for this (part of the) battle
    * Fleets data (includes supports if used) : 
        * Ship data (Level, id, morale, their stats, fuel and ammo left before battle)
        * Their equipments (Level, proficiency, slots, expansion slots)
    * Air base data : 
        * Chosen nodes to strike
        * Planes data (level, proficiency, slots, morale)
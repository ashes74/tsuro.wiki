Player 
-----
    this.uid = uid;
    this.marker;   //color 
    this.x;        //x coordinate of next space to enter
    this.y;        //y coordinate of next space to enter
    this.i;       //index of the point on the next space to enter
    this.tiles;    // maximun 3 tiles
    this.canPlay = true; // if a player dies, it will be changed to false

Point
----- 
    this.spaceId //spaceyxi - space001
    this.neighbors //array of linked points 
    this.travelled = false; //bool: has this point been traversed
    this.spaces = space //list of spaces connected to point 


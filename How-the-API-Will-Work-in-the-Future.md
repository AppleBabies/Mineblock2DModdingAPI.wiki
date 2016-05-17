Currently the Mineblock 2D API is not finished or even close heck, it has yet to be started in an actual project. But you will see here on GitHub I a working on a simple skeleton of what the API may look like in the future.
     For the safety of everyone who plays the game, the API will allow limited access to certain game items, as some things contain sensitive things such as storing host information temporarily in multiplayer (which should NEVER be seen by anything other than the game) and also GameJolt username and password input which could easily be messed with. You will have access to things such as the Player, world, entities, blocks and materials, texture resources, and strings.
     This is how the API will be set up eventually, at least it is my hope:
`




          public class MineblockMod {
                                            //Mod name, author, (double) version
          public static final MineblockAPI api = new MineblockAPI("Example Mod", "John Doe", 1.0);
           
           //Tell Mineblock to listen to this class as the main mod one.
           api.declareMainPath(this);
           //Next, we add our other classes that we have created. These are the "modded" classes, the actual code you         write. Example is below.
           api.add(new ExplosionMaker());
     
           }





`

Above was our main class. Below is what our "ExplosionMaker.class" file would look like:
`




     public class ExplosionMaker{

     MineblockAPI api = MineblockMod.api;
   
     public void clickLeft(ClickLeftEvent event){
        if(api.getPlayer().getName().equals("John_Doe")){
               return;
        }
     api.getPlayer().getTerrain().explode(api.getPlayer().getX(), api.getPlayer().getY(), 5);
     }
}   




`
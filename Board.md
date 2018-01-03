Make a scoreboard with Spigot Api is a pain, but with the Board Api all will be simpler.

## Create a board:
```java
class MyBoard implements Board {
     @Override
     public String getTitle(Player holder) {
         return ChatColor.BLUE + player.getName();
     }
 
     @Override
     public List<String> getLines(Player holder) {
         List<String> lines = new ArrayList<>();
         lines.add("My name: " + player.getName());
         lines.add("My health: " + player.getHealth());
         lines.add("My food lev: " + player.getFoodLevel());
         lines.add(ChatColor.YELLOW + "---"); // Simple separator
         lines.add(""); // Empty line
         return lines;
     }
 }
```

## Open a board to the player:
```java
MyBoard board = new MyBoard();
BoardView view = board.create(player);
```
The `BoardView` is an "instance" of the board, generated each time you show a board to the player. You can use it to update the board lines, like follows.

## Update board lines:
```java
view.update();
```
This method will call your `getTitle(Player)` and `getLines(Player)` that you've defined in your board.


***

That's great but how do I set a line in a specified position?

You can't, you generally don't want to do it. If you have to, you may create another board.
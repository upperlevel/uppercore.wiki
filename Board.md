Make a scoreboard with Spigot Api is a pain, but with this Api all will be simpler.

# Create a Board:
`class MyBoard implements Board {`
`   @Override`
`   public String getTitle(Player holder) {`
`      return ChatColor.BLUE + player.getName();`
`   }`
``
`   @Override`
`   public List<String> getLines(Player holder) {`
`      List<String> lines = new ArrayList<>();`
`      lines.add("My name: " + player.getName());`
`      lines.add("My health: " + player.getHealth());`
`      lines.add("My food lev: " + player.getFoodLevel());`
`      lines.add(ChatColor.YELLOW + "---"); // Simple separator`
`      lines.add(""); // Empty line`
`      return lines;`
`   }`
`}`

# To open a Board to the player:
`MyBoard board = new MyBoard();`
`BoardView view = board.create(player);`
The BoardView is "an instance of the board", generated per player. You can use it to update the board lines.

# To update Board lines:
`view.update();`
This method will call your `getTitle(Player)` and `getLines(Player)` that you've defined for your Board.

Ok but... how can I set a lines in a specified position?
You can't, you generally don't want to do it. If you have to, you may create another Board.
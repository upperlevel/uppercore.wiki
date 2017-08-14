The Vanilla Minecraft scoreboard was thought to have each line associated to a player, to display his name and score. However, most of times, you might want to have custom lines with any message detached from the player. This thing is really difficult to do with the Bukkit API and for this purpose, we created this API that helps you to make scoreboards with a really user-friendly approach and avoids you banging your head on the desk.

# Tutorial

## How to make a "fixed board"
A "fixed board" is basically a board that does not need updates, we'll start learning this because is the simpler to understand.
To create a fixed board you have to do like this:
```java
Board myFixedBoard = Board.builder("Hello world!")
        .append(FixBoardSection.builder()
                .add("First line")
                .add("Second line")
                .add("") // empty line
                .add("and so on...")
                .build())
        .build();
```
## How to make a "dynamic board"
A dynamic board is a board that has some lines that must be updated during as a result of some event or after some time interval. Let's start by creating our scoreboard.
```java
Board myDynamicBoard = Board.builder("Dynamic board!")
        .append(new BoardSection() {
            @Override
            public List<String> render(Player player, PlaceholderRegistry placeholders) {
                return Arrays.asList(
                        "Player name: " + player.getName(),
                        "Countdown: " + game.getCountdown(),
                        "",
                        "Player money: " + eco.getMoney(player),
                        "",
                        "Website: www.upperlevel.xyz"
                );
            }
        })
        .updateInterval(10)
        .build();
```
The board showed, displays the name of the player who is watching it, an hypothetical countdown of the game the player's in it's money and a fixed line contained the website. We'll see the functionality of the PlaceholderRegistry further. As you can see, we also put an "update interval" of 10 ticks (half a second), then the board will resolve its lines each 10 ticks.

## Open your board

Open the two boards is pretty simple:
```java
Uppercore.boards().view(player).setBoard(myBoard);
```

## Manually update your board

If you want to update it manually just re-renderize the player board view:
```java
Uppercore.boards().view(player).render();
```


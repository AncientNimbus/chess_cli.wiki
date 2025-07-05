# Designing the Serialisation Format

In this DevLog, I want to cover the data structure for this project. The article will touch on my approach and considerations I made in order to achieve the vision I am aiming for.

## **Purpose**

For starters, let me quickly break down the outcome I am trying to achieve. The game is hosted within a wrapper also known as Ruby Arcade. You can think of this as a lobby where you can play different games. To launch a game, the user is required to enter a launch command and only then will the game be launched. This implementation was designed in my earlier projects, but unlike previous implementations, this version will incorporate a persistent player profile that is created upon launch. The concept is akin to a game profile on PlayStation, Steam… where user profiles along with game saves are stored in one identity marker. In my case, it is a highly simplified version of it.

Here is an overview of the data structure: `user => uuid, username, app, saved_timestamp, stats`.

Since the profile is not targeted towards a specific game, the structure should be generic and extendable. With that in mind, I have decided to store the game data in a nested hash fashion under the `user => app => chess`. As you can imagine, the chess game can easily be swapped with other games and services without affecting the core data structure.

## **Data structure design for chess**

With that out of the way, let's talk about the data structure for the game chess. Unlike many other board games, chess has one of the most rigorous sets of rules in terms of movement notations, play style and data handling. This presents me with a perfect opportunity to practise cross-platform compatibility and application design that have taken global standards into consideration.

Due to the nature of this project, I am assuming that most people will likely visit my game for only a brief period of time. With that in mind, I want to introduce a way for users to migrate their progress to popular web apps such as chess.com and lichess.org.

## **Exploring FEN and PGN standards**

During my research, I have come across two data structure standards.

FEN is the abbreviation of Forsyth-Edwards Notation. It is the standard notation to describe positions of a chess game. The data looks something like this: `*rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR*`. As you can see, without any deep understanding, it is rather difficult to understand what is happening here. It also introduces additional challenges as my game is mainly processing algebraic notation. With that in mind, I quickly shifted my focus towards the PGN standard.

PGN is the abbreviation of Portable Game Notation. It is a standard format that is machine-friendly yet remains very readable by humans. For the scope of this project, adopting this format is ideal, as the notation style is algebraic and turn-based. It also supports mid-game or finished game export, so this standard has my needs covered. That said, implementing PGN is not without its own challenges.

Here is a sample of how PGN data looks:

```
[Event "Casual Game"]
[Site "Online"]
[Date "2025.06.23"]
[Round "-"]
[White "Alice"]
[Black "Bob"]
[Result "1-0"]

1. e4 e5 2. Qh5 Nc6 3. Bc4 Nf6 4. Qxf7# 1-0
```

This format features a variety of tags, newlines, double quotes and turn-based notations that are nested and scattered across different lines. I suspect many bugs might arise when working on this module, and setting up test suites early on will be quite useful.

## **Compatibility-driven design**

Another interesting aspect of the PGN format is that not only can you import an unfinished game, it is also possible to import a session where certain metadata is missing! This introduces another level of consideration when working on data formatting and parsing, as I need to be mindful that not all metadata will be present.

Given the design constraints, I have set the current data structure to look something like this:

```
chess => session => {event, site, date, round, white, black, result, moves}
```

Since I have established my data structure with PGN in mind, it is just a matter of assigning the right value in the right place and the parsing method should hopefully handle the export gracefully.

---
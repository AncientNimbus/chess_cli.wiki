# Log-01 | Gearing Up

After months of hard work learning Ruby, I have finally reached the final section of the Ruby course where the assignment is to create a chess game that's playable in the terminal. It is a very exciting project for me as I am a fan of chess and I am eager to put everything I have built in my earlier projects into a user-friendly game system.

Below is a short summary of features I am considering to include in this project:

In the [Mastermind](https://github.com/AncientNimbus/rb-mastermind) project, I have explored coloured interface, animated text output and minimax solver. The animated text output presented a responsive experience which is worth revisiting for this project.

In the [Hangman](https://github.com/AncientNimbus/rb-hangman) project, I have explored setting up a mini terminal app wrapper, external text file and user data serialisation, where users have the opportunity to first load up the app wrapper, explore available games and launch them via terminal command pattern. Whilst the game itself features autosave and player data retrieval, where game sessions are persistent. Since chess can be a long game, robust data serialisation will be a core feature to explore.

In the [Connect Four](https://github.com/AncientNimbus/rb-connect-four) project, I have explored methods performance optimisation, localisation-ready system, and with the core objective being incorporating TDD in my workflow. With that in mind, I focused my efforts on making sure all the critical elements are tested such as core game logic and file retrieval operations. One of the core logics in Connect Four is validating possible winning sequences that could occur in all 8 directions. I think the algorithm I have written can be repurposed for the chess game, though it is too soon to know if that's the case.

In summary, I am hoping to fine-tune my existing game system further and focus on making a robust chess game that's enjoyable to interact with given the current scope.

## **Gameplay research**

To understand chess better, I decided to first research the gameplay of chess, how different moves are narrated and commentated throughout international competitions. 

I have discovered that [Algebraic notation](https://en.wikipedia.org/wiki/Algebraic_notation_(chess)) is the most commonly accepted method to represent chess moves and with it being the only form of notation recognised by the international chess body, I will certainly keep this standard in mind when working with internal logic as well as the user-end experience. That being said, and perhaps it is due to the fact that I am not too familiar with algebraic notation at this stage, I find it somewhat rigid to engage with in a terminal setting. Hence, I will also be exploring the possibility of allowing players to use a more expressive and natural way to express chess movements such as 'knight to h3' which will represent 'Nh3'.

This is the end of my first dev log for this project. I hope you find it insightful. Stay tuned for more updates in the near future.

![Chess scene from HP](https://64.media.tumblr.com/9a46d5739e6cc33859616e3f19ac1892/tumblr_muxw4mjb481qdv8mto2_500.gif)

---

# Log-02 | The Many Ways to Express a Chess Move

In this DevLog, I want to touch on my research on how chess is played across different generations and the ingenuity of how chess was made available to everyone regardless of background and nationality. I will keep this brief as the main purpose of this log is to help me through this iterative process and problem understanding.

## **Correspondence chess**

People have been playing chess long before computers were invented. To facilitate the need for remote play, postal services were used to transmit moves between one party and another, and even across continents! With the possibility of encountering players who might not share the same language, the chess society around the globe decided to create an international standard so that chess could be played consistently regardless of where you may be.

## **Algebraic Notation**

Algebraic notation is the official standard for expressing chess movements. It is easy to follow (not so easy for me at the moment), and it is globally accepted across competitions and teaching materials. I am surprised to learn that there is even [training](https://lichess.org/training/coordinate) to help you memorise this system better. To express a move, you might write 'Nxc6' which represents 'Knight captures c6'. As you can see, it is quite machine-friendly too. This system also features a clever way of handling special moves such as castling '0-0' for 'Castling Kingside'.

## **Numeric Notation**

Numeric notation is another way to express a chess move. Unlike algebraic notation, alphabetic letters are not required. Instead, this system solely relies on numbers. The grid is assigned a 2-digit number starting from 11 to 88. For instance, '52-54' will mean 'Pawn to e4' and '54x55' will mean 'Pawn captures on d5'. As you can see, this is quite straightforward but requires memorisation of grid numbers to play efficiently.

## **Natural Language**

I find expressing chess moves the natural way very elegant. This prompt-like approach rather reminds me of coding in Ruby and Python, where expressiveness is favoured over machine-like code. There is a charm to it when one can express by typing 'Pawn promotes to queen', 'Castling Kingside', 'Rook takes e8', etc. In a terminal game setting, where mouse actions are less likely to be the case, allowing users the ability to express this can be entertaining.

## **The Problem**

We all know that the notation system is very concise and with practice it will likely be most people's default way of communicating chess, but sometimes one may want to play with a more expressive, natural approach, like with your voice. Hence, I want to explore whether it is possible to create a conversation system to parse commands such as 'Bishop to c4' to 'Bc4'. I think it will be a great addition to my terminal chess game since the main way of interaction is through input prompts. That said, I am pretty sure it will not be a simple task as there are many areas and edge cases that might arise throughout the development. Therefore, this is going to be my stretch goal once the core logic is completed.

## **Further reading**

If you wish to learn more about chess notation, this [page written by Edward Winter](https://www.chesshistory.com/winter/extra/notation.html) covers this topic in great detail.

---

# Log-03 | Designing the Serialisation Format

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

# Log-04 | Let's talk about the Chessboard

In this DevLog, I want to cover how I go about designing the chessboard. This log will touch on various subjects from research, issues I encountered and my current approach to addressing these problems. Bear in mind that all the processes I mention here are subject to change.

I think the chessboard deserves a dedicated log as it is the centrepiece of this project. After all, users will be looking at this during their play sessions, and it will likely be one of the primary focuses when evaluating their experience with this application. Another primary focus will certainly be the input experience, which I will cover in the upcoming log.

If you are not familiar with how a chessboard should look, here is a quick summary of its characteristics:

- A board with 64 squares, with 8 rows and 8 columns
- Standard design features alternating colours between squares, also known as a chequer pattern
- The chequer pattern should have a distinct contrast so that both players should be able to identify chess pieces on the board easily
- According to international standards, the term 'Rank' refers to the horizontal row of the board and the term 'File' refers to the vertical column of the board

## **The Square problem**

When designing the chessboard, I discovered early on that it is actually quite difficult to create a square in a terminal setting. This is due to the fact that each character space is rectangular by default, and depending on which font type you use, your output may differ.

I know there are terminal applications out there that use a graphical interface plugin, and that images can be loaded as texture maps, but that's out of the scope for this project, and it is not the visual outcome I am after.

So what visuals am I after? I want a retro, text-based look that features mainly unicode characters. With that in mind, I looked up many different character sets within the unicode library and drafted my first layout. This design focuses on establishing the 'square' structure, board presentation and providing helpful coordinate markers. Here is a screenshot of the output on terminal.

![v1-visual](https://github.com/user-attachments/assets/f439fe73-cfb4-46be-a4ea-a34656b147dd)

This board design is published as a [gist](https://gist.github.com/AncientNimbus/c85f5a4289f95e1fd6fc27a7a93be310), feel free to adopt this in your project.

## **The Chequer Pattern problem**

Whilst the design above certainly gets the job done, it has a problem that unfortunately led me to change my design. Take a pause here and guess what the problem is. When you are ready, read on.

Although my initial design managed to create a close to perfect square, each square can't be filled with background colour via ANSI sequence without affecting the adjacent squares. The visual result is choppy and looks buggy, and that's not going to be appealing from a user's point of view.

So I am left with two options: stick with the choppy look or simply leave the board unpainted. The latter will still look great if I am after a minimalistic approach, as terminal apps have many great theme settings that can make elegant text-based designs speak for themselves.

Introducing the third option, aka back to the drawing board.

## **Accessibility-first design**

My current chessboard iteration embraces the use of whitespace. Instead of relying on unicode box-drawing characters, I realised that the easiest way to create a chequer pattern is simply by colouring the background of a whitespace and letting the colour form a grid by itself. This approach also solves a few other issues.

Firstly, the end presentation can be controlled. Due to the fact that terminal settings can neither be controlled by a program nor is it a good idea to alter the user's device, colouring the background as well as the chess pieces can ensure most devices will share a similar experience.

Secondly, the size of the chessboard can now be changed more easily. I noticed that with extra space added, a square structure can still be achieved, with smaller chess pieces being the main trade-off. Whilst this design may not feature the most perfect square, I think the benefit of having the chequer pattern displayed properly outweighs in this setting, but it is still early for me to draw a conclusion.

![v2-visual-compare](https://github.com/user-attachments/assets/deefd8f9-45f6-418b-bf85-a2b757bec0a1)

I hope you enjoy reading this log. Stay tuned for my next update.

---

# Log-05 | Developing the Prompt

As hinted in the previous DevLog, this log will mainly focus on how I develop the input handling experience for this project. I will dive into the technical challenges and considerations I made during my iterative process. It is important to note that the project is still work-in-progress, so many elements may be altered over time, but the core approach will likely remain similar.

First, let's start off with one simple question: How do people interact with the Terminal? Well, via user input of course. But how will the computer understand what we have entered? And that's how commands were invented. Most, if not all, Terminal programs' main operation handling is done via keyboard inputs, and through a series of properly arranged keywords, a pattern is formed. When a user enters this special sequence of words, a specific action will be triggered. That's essentially what commands are all about.

Oftentimes, I hear a common phenomenon where people are wary when using the Terminal because it looks scary and they are afraid a wrong command can trigger catastrophic events. Whilst technically possible, good terminal applications usually have safeguards in place to do the following:

1. Prevent an operation from taking place due to incorrect values
2. Re-prompt the user when incorrect values are found
3. Provide help at any point during the usage of the program
4. User interactions should not lead to a program crash

## **The Butterfingers Problem**

In my humble opinion, entering a wrong command should not be treated as an exception. Instead, a wrong command event should be part of the core design pipeline from the very beginning and consideration should be made at every prompt request. This may seem like a lot of extra work, but these are mostly thinking/planning works and if done right, it will save you time tremendously over the course of the development process.

From a technical point of view, Ruby has many excellent methods that can help solve this problem easily and they are surprisingly versatile to use.

`#match` is heavily used throughout the program. In fact, this very function sits at the heart of my prompt user method. Without it, it simply won't work as effectively as I wanted. For this to work, Regular Expressions plays a huge role in this, as I essentially built a system that caters to this very module.

Regular Expressions may seem like a random string of letters and symbols, but it is actually a pattern. Once you understand how it works, it is like magic. It is no wonder why this framework is heavily used in form validation, account registration, banking and more. With Regular Expressions, you can create a pattern that matches everything, and that's no good. So how do you go about creating a good pattern? The answer to this is simple: Understand the purpose.

Let's say I want to create a file name that should be safe to use in a cross-platform setting, a name that is not likely to cause conflicts.

```
[\sa-zA-Z0-9._-]+
```

This pattern accepts whitespace, lowercase and uppercase characters between a to z, 0 to 9 as well as three commonly used symbols `.`, `_` & `-`. The square brackets ensure each character matches this pattern and the plus sign at the very back allows this to take place one or unlimited times. With this pattern, you can gather safe values from the user that's also easy to work with. For example, you may want to perform an operation to trim all the whitespace or make all characters lowercase.

As for my use case, the pattern is a little more complex as it features a method that creates expressions depending on the type of values I am requesting from the user. It also needs to support a set of command patterns I created. The best way to put it into context is by seeing the screenshot below.

<img width="752" alt="log-05-intro" src="https://github.com/user-attachments/assets/61c30cc7-172e-4f56-9d70-10dc995cacae" />

What you are seeing is part of the intro sequence, which is also the first entry point of the program. Here I am requesting the user to choose between two modes: Create a new profile or Load a profile. To ensure an accurate return value, I only allowed 1 or 2, but the twist here is that I need to offer a way for the user to exit the program too. That's where I leverage the capture group pattern within the regular expressions framework. The pattern will look something like this:

```
/\A([1-2]|--(exit|help|info).*?)\z/
```

This pattern will enable the ability to accept a flag-style command pattern `--exit`, and a corresponding function will be triggered. You will notice that when an invalid value is entered, a re-prompt will be triggered with a warning message that suggests a proper format the prompt is expecting. Another aspect worth mentioning is that the icon on the left is coloured and it will change from `?` to `!` to provide better user feedback. This is inspired by the prompt styling from GitHub CLI.

## **The Arrow Keys Problem**

During the development, I discovered a minor but noticeable issue when collecting user input and it is the ANSI escape sequence. With the standard `gets`, this is what you will normally get when you type `-> #=> ^[[c`, and for the most cases, that's not what a user wants when interacting with a chess program.

After some research, I have found the `ReadLine` module within the Ruby built-in library, but for some reason, the documentation for this module is quite scattered. That being said, it is a super useful module that returns the regular usage of the arrow keys, where you can navigate between characters to modify your response. It also features history where you can use the upper arrow to get a copy of your previous responses. In short, this module helped elevate the user experience massively when compared to `gets`.

I hope you enjoy reading this log. In the upcoming logs, I will start diving into the chess game itself. Stay tuned for my next update.

---
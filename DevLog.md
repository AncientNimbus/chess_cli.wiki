# Log-01 | Gearing Up

After months of hard work learning Ruby, I have finally reached the final section of the Ruby course where the assignment is to create a chess game that's playable in the terminal. It is a very exciting project for me as I am a fan of chess and I am eager to put everything I have built in my earlier projects into a user-friendly game system.

Below is a short summary of features I am considering to include in this project:

In the [Mastermind](https://github.com/AncientNimbus/rb-mastermind) project, I have explored coloured interface, animated text output and minimax solver. The animated text output presented a responsive experience which is worth revisiting for this project.

In the [Hangman](https://github.com/AncientNimbus/rb-hangman) project, I have explored setting up a mini terminal app wrapper, external text file and user data serialisation, where users have the opportunity to first load up the app wrapper, explore available games and launch them via terminal command pattern. Whilst the game itself features autosave and player data retrieval, where game sessions are persistent. Since chess can be a long game, robust data serialisation will be a core feature to explore.

In the [Connect Four](https://github.com/AncientNimbus/rb-connect-four) project, I have explored methods performance optimisation, localisation-ready system, and with the core objective being incorporating TDD in my workflow. With that in mind, I focused my efforts on making sure all the critical elements are tested such as core game logic and file retrieval operations. One of the core logics in Connect Four is validating possible winning sequences that could occur in all 8 directions. I think the algorithm I have written can be repurposed for the chess game, though it is too soon to know if that's the case.

In summary, I am hoping to fine-tune my existing game system further and focus on making a robust chess game that's enjoyable to interact with given the current scope.

**Gameplay research**

To understand chess better, I decided to first research the gameplay of chess, how different moves are narrated and commentated throughout international competitions. 

I have discovered that [Algebraic notation](https://en.wikipedia.org/wiki/Algebraic_notation_(chess)) is the most commonly accepted method to represent chess moves and with it being the only form of notation recognised by the international chess body, I will certainly keep this standard in mind when working with internal logic as well as the user-end experience. That being said, and perhaps it is due to the fact that I am not too familiar with algebraic notation at this stage, I find it somewhat rigid to engage with in a terminal setting. Hence, I will also be exploring the possibility of allowing players to use a more expressive and natural way to express chess movements such as 'knight to h3' which will represent 'Nh3'.

This is the end of my first dev log for this project. I hope you find it insightful. Stay tuned for more updates in the near future.

![Chess scene from HP](https://64.media.tumblr.com/9a46d5739e6cc33859616e3f19ac1892/tumblr_muxw4mjb481qdv8mto2_500.gif)

---

# Log-02 | The Many Ways to Express a Chess Move

In this DevLog, I want to touch on my research on how chess is played across different generations and the ingenuity of how chess was made available to everyone regardless of background and nationality. I will keep this brief as the main purpose of this log is to help me through this iterative process and problem understanding.

**Correspondence chess**

People have been playing chess long before computers were invented. To facilitate the need for remote play, postal services were used to transmit moves between one party and another, and even across continents! With the possibility of encountering players who might not share the same language, the chess society around the globe decided to create an international standard so that chess could be played consistently regardless of where you may be.

**Algebraic Notation**

Algebraic notation is the official standard for expressing chess movements. It is easy to follow (not so easy for me at the moment), and it is globally accepted across competitions and teaching materials. I am surprised to learn that there is even [[training](https://lichess.org/training/coordinate)](https://lichess.org/training/coordinate) to help you memorise this system better. To express a move, you might write 'Nxc6' which represents 'Knight captures c6'. As you can see, it is quite machine-friendly too. This system also features a clever way of handling special moves such as castling '0-0' for 'Castling Kingside'.

**Numeric Notation**

Numeric notation is another way to express a chess move. Unlike algebraic notation, alphabetic letters are not required. Instead, this system solely relies on numbers. The grid is assigned a 2-digit number starting from 11 to 88. For instance, '52-54' will mean 'Pawn to e4' and '54x55' will mean 'Pawn captures on d5'. As you can see, this is quite straightforward but requires memorisation of grid numbers to play efficiently.

**Natural Language**

I find expressing chess moves the natural way very elegant. This prompt-like approach rather reminds me of coding in Ruby and Python, where expressiveness is favoured over machine-like code. There is a charm to it when one can express by typing 'Pawn promotes to queen', 'Castling Kingside', 'Rook takes e8', etc. In a terminal game setting, where mouse actions are less likely to be the case, allowing users the ability to express this can be entertaining.

**The Problem**

We all know that the notation system is very concise and with practice it will likely be most people's default way of communicating chess, but sometimes one may want to play with a more expressive, natural approach, like with your voice. Hence, I want to explore whether it is possible to create a conversation system to parse commands such as 'Bishop to c4' to 'Bc4'. I think it will be a great addition to my terminal chess game since the main way of interaction is through input prompts. That said, I am pretty sure it will not be a simple task as there are many areas and edge cases that might arise throughout the development. Therefore, this is going to be my stretch goal once the core logic is completed.

**Further reading**

If you wish to learn more about chess notation, this [[page written by Edward Winter](https://www.chesshistory.com/winter/extra/notation.html)](https://www.chesshistory.com/winter/extra/notation.html) covers this topic in great detail.

---
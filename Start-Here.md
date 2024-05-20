This tutorial will guide you through the first steps of creating a simple template and data set.

# What you will need
First, you will need to get the code into your computer by downloading, cloning or forking this repository. 
See the README to check the package dependencies, and make sure you have all required packages.

CardGen uses XML templates and data sets. Likely, you will want to use custom fonts and images for your cards as well. The easiest way to set up your working environment is by creating a folder in which to store these files.

The suggested structure is:
```
v CardGenData     // A folder, somewhere in your computer
  v Project X     // A project's folder
    > img         
    > fonts
    > output 
    - template_project_1.xml
    - dataset_project_1.xml
```
Go ahead and create this structure. We will call our new project `Poker Deck`.

# Run it
Open a command shell at the root of CardGen and run:

`python card-gen.py "<path to CardGenData>/Poker Deck/output" "<path to CardGenData>/Poker Deck/template_spanish_deck.xml" "<path to CardGenData>/Poker Deck/dataset_spanish_deck.xml"`

After executing this command, a new browser window will appear, likely Chrome.

That's all! Now we can open our template and data set in any text editor and modify them. The browser will refresh live as we make changes!

Careful! Closing the browser window will stop the running process.

# The Poker Deck
According to [Wikipedia](https://en.wikipedia.org/wiki/Standard_52-card_deck): 
> A standard 52-card French-suited deck comprises 13 ranks in each of the four [suits](https://en.wikipedia.org/wiki/Suit_(cards)): clubs (♣), diamonds (♦), hearts (♥) and spades (♠). Each suit includes three [court cards](https://en.wikipedia.org/wiki/Court_cards) (face cards), [King](https://en.wikipedia.org/wiki/King_(playing_card)), [Queen](https://en.wikipedia.org/wiki/Queen_(playing_card)) and [Jack](https://en.wikipedia.org/wiki/Jack_(playing_card)), with [reversible](https://en.wikipedia.org/wiki/Reversible_(cards)) (i.e. [double headed](https://en.wikipedia.org/wiki/Double-headed_cards)) images. Each suit also includes ten numeral cards or pip cards, from one (Ace) to ten. (...) In addition, commercial decks often include from one to six [Jokers](https://en.wikipedia.org/wiki/Joker_(playing_card)).

Most importantly, each suit of the Poker deck is made out of single symbols, with the exception of the court cards, which have their own images:
![A standard Poker Deck](https://upload.wikimedia.org/wikipedia/commons/thumb/0/02/Piatnikcards.jpg/880px-Piatnikcards.jpg)

Which is ideal for us to see a lot of what CardGen can achieve with so little!

## Images
WIP

## A Custom Font
WIP

# Step by step
You do not need to be running the project to follow along this guide, but it will be helpful to visualize all the changes you are making! Running the project is therefore encouraged.

## The Aces
WIP

## Two through Six
WIP

## Seven through Ten
WIP

## The Court Cards
WIP

# You are done!
That's it for this tutorial! I hope it helped you understand the basics of CardGen and how it works.

There is so much more it can do, though! You will find detailed documentation about all of it in this wiki. Feel free to peruse the Tutorials section to learn how to replicate your favourite cards, and have a look at the `examples` folder in the project to see things in action.

And above all, have fun!



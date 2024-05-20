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
These are the steps to run the project. However, if you do not have a working project, the command will fail.

If you follow the Step by step guide bellow, it will tell you exactly when to start running the project. 

But just in case you are coming back to pick it up where you left, here is how:

Open a command shell at the root of CardGen and run:

`python cardgen.py "<path to CardGenData>/Poker Deck/output" "<path to CardGenData>/Poker Deck/template_spanish_deck.xml" "<path to CardGenData>/Poker Deck/dataset_spanish_deck.xml"`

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
At first, running the 
You do not need to be running the project to follow along this guide, but it will be helpful to visualize all the changes you are making! Running the project is therefore encouraged.

## The Generic Card
Looking at the image above, we rapidly identify things that all cards have in common; symbol placement, fonts, colours...

There is one thing that we can abstract from them all, a generic characteristic they all present; the number and the suit of the card is printed four times, one for each corner.

Replicating that will be our first point.

Open your template file, `template_poker_deck.xml`. For safety, we will start all XMLs with the following header:
`<?xml  version="1.0" encoding="UTF-8" standalone="no"?>`

A template in CardGen is the generic definition of a card type. A template has two sides, called _front_ and _back_. Each side will contain a list of sections defined by us.

A template file may have one or more templates. This allows for variations inside of a deck, should we need them. All templates must be inside a `<template-set>` node, like so:
```
<?xml  version="1.0" encoding="UTF-8" standalone="no"?>

<template-set>  
</template-set>
```

To define our new template, we will need to use a `template` node. `template` nodes have three attributes we must fill; _card-type_, _width_ and _height_. 
* _card-type_ will be the ID for this template. It must be unique, otherwise, the last template in the file to have the same ID will be preferred.
* _width_ and _height_ are the dimensions of the card. You may express these in `px`, `mm`, or any other CSS compatible unit of measurement. If no units are provided, it will default to real-life millimeters.

Write or copy the following text inside the `template-set` node, and press Save.
```
    <template card-type="generic" width="64" height="89">
    </template>    
```

A card has two sides. In CardGen, they are defined with the keyword sections `front` and `back`. You do not need to define both, and CardGen does not care about which side is supposed to have the figures and which has the pattern.

For now, we are only going to create the side with the symbols. For me, that is the front, so I will write:
```
    <template card-type="generic" width="64" height="89">
        <front>
        </front>
    </template>    
```
But feel free to use `back` instead!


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



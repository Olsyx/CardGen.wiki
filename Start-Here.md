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
Go ahead and create this structure. We will call our new project `Spanish Deck`.

# Run it
Open a command shell at the root of CardGen and run:

`python card-gen.py "<path to CardGenData>/Spanish Deck/output" "<path to CardGenData>/Spanish Deck/template_spanish_deck.xml" "<path to CardGenData>/Spanish Deck/dataset_spanish_deck.xml"`

After executing this command, a new browser window will appear, likely Chrome.

That's all! Now we can open our template and data set in any text editor and modify them. The browser will refresh live as we make changes!

Careful! Closing the browser window will stop the running process.

# The Spanish Deck
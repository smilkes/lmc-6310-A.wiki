# Using Data :)
You can use data differently to create a generative interactive piece. We will explore two possibilities, and will point to a third way if time permits. 

Here are useful P5 resources for program flow and interactivity

1. Program flow
https://p5js.org/learn/program-flow.html

2. Mouse interactivity
https://p5js.org/learn/interactivity.html

## User Input
From examples in the previous lab, we saw ways in which the user's input could directly modify the effects displayed: in the spirograph, pressing space would activate the tracing of the circles; in some of your examples, the user's click or mouse position would determine colors, movements and shapes. For your final project you could make a more complex and interactive version including these examples. 

To recapitulate, some of these interactive data input possibilities are:
* Mouse inputs: clicks or mouse position

https://www.youtube.com/watch?v=Yw4zElCBjSs

* Keyboard input: typing

https://p5js.org/examples/input-keyboard.html

* On Mobile (only on your phone)
1. Accelerometer

https://editor.p5js.org/shiffman/sketches/BJxoCbdxx

or

https://editor.p5js.org/nick7z/sketches/CMn8f6B_E

2. Touch 

https://editor.p5js.org/bengrosser/sketches/GYPSrhPZe

## API data

API stands for Application Programming Interface. It's an intermediary program that allows you to request data offered by someone else's servers. If you want to learn more about APIs you can read this: https://www.freecodecamp.org/news/what-is-an-api-in-english-please-b880a3214a82/

Places to find APIs:
https://github.com/public-apis/public-apis

With P5 you can query data in various formats. We will focus on JSON. You could work with CSV data easily as well, but we will not cover this in class.
We will first start with a **basic overview of the JSON format** and how to load it on P5. 

**Follow along here** https://editor.p5js.org/smilkes3/sketches/cvednjjxG

1. We grabbed a bird database from https://github.com/dariusk/corpora/tree/master/data
2. We added it to a file in our p5 editor sketch as 'birds.json'
3. We use the loadJSON() in a variable to load data synchronously. Asynchronous interaction will be slightly different.
4. We can use this data to visualize whatever we care about in this dataset. 

**Now for working with an API asynchronously** 

1. Find an API you want to grad data from. You'll need to google them and get familiar with their documentation. 
2. Most APIs will require you to register for a key. Find one that offers free access. I'll demonstrate using this one https://www.weatherbit.io/api/weather-current
3. Code along. We will make a very simple demonstration that will cover basic interactive querying. 


**Most of the examples are based on the coding train. It's fun and approachable. It's worth your time especially if you're in DM**
The coding train's Json+ API videos start here https://www.youtube.com/watch?v=rJaXOFfwGVw&vl=en
The stuff we are doing are many of these videos compressed for time.
Another example using The New York Times API https://www.youtube.com/watch?v=UCHzlUiDD10

And GIPHY https://www.youtube.com/watch?v=RPz75gcHj18

## Working on your local machine as opposed to the P5 editor has some advantages, like using a prettier code editor and mixing in regular Javascript, using bigger libraries that require download, etc. But you will need to run a local server.

This means you will run python from your terminal and open a server in your local host. Troubleshooting this individually would be onerous online, so I count on you checking out this tutorial https://www.youtube.com/watch?v=UCHzlUiDD10 or google how to do it on windows machines if you are set on it. It should not be too hard if you have  some familiarity with python and the terminal. Otherwise I would recommend you to stick to the P5 editor.
 
https://ml5js.org/getting-started/hello-ml5/






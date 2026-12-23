# Entry 2
##### 12/20/26

## Content
I chose Phaser for my project. My partner and I have continued to do more research and testing on our project. I have been choosing what to research by thinking about a part of the game I don't know how to do. Then, I try to solve it or figure out how it works.

One thing that I thought of was that, in our game, things are going to be falling. However, it would look weird if they were falling at a constant rate. They need to be accelerating. This is also known as gravity. This is the code that makes this happen:
```js
let gravity = 0.5;
let y = 0, speed = 0;

const canvas = document.createElement("canvas");
canvas.width = 300;
canvas.height = 300;
canvas.style.background = "#0f172a";
document.body.appendChild(canvas);

const ctx = canvas.getContext("2d");

function loop() {
  speed += gravity;
  y += speed;
  if (y > 280) { y = 0; speed = 0; }

  ctx.clearRect(0, 0, 300, 300);
  ctx.fillStyle = "#facc15";
  ctx.fillRect(140, y, 20, 20);
  requestAnimationFrame(loop);
}
```
This makes the object accelerated through using ```let gravity = 0.5;```, ```1speed += gravity;```
 and ```y += speed;```.

 Over winter break, I plan to learn how to make a replay button.

## Engineering Design Process
I am still in the first step of the engineering design process. So far, I have researched my tool and thought about how to apply it to my game. Moving forward, I hope to continue doing the same thing, along with communicating with my partner to get a better idea of what we want our final project to look like. Specifically, I want to piece together parts that I've already researched and learn parts that I'm missing. I think that starting to figure out how things work together will show me what I'm missing. I'm not trying to start my project, but I am trying to see how everything is going to work together.

## Sourses 
One of the sources I used was this [video](https://www.youtube.com/watch?v=jHTRu4iNTcA). It gave a good introduction to Phaser, and they are the same people who have this big website that is a really good tutorial on how to use Phaser. Another source that I used was [phaser.io](https://phaser.io/tutorials/making-your-first-phaser-3-game/part9); it gave me good starter code that I could use to understand Phaser.

## Skills
One skill I learned has been how to think ahead and plan. This skill is very useful because, when working on any project, you have to have a plan going into it. Having a plan makes everything a lot easier because you know exactly what you need to do step by step.

Another skill I learned has been how to communicate with a partner or colleague. I think this is very important because, in a professional environment, you are frequently going to have to speak to those around you. Having more experience doing this has made me more comfortable and feel more prepared for when I have to do it in the future, in a higher-stakes setting like a job.

[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)

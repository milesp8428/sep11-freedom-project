# Tool Learning Log

## Tool: Q5play

## Project: You are Isaac Newton and there are falling fruit and you can only be hit by the falling apple. 

---

### 10/25/26:
* I found this website to be very useful [q5play]([https://docs.github.com](https://q5play.org/learn/)).
* it lets you lean it though given you challenges
* I click on the physics tab because I thought that that would be interesting and it would have a lot to do with my project.
* I learned how to make a sprit that falls to the ground
```js
  await Canvas(250, 200);
world.gravity.y = 10;

let ball = new Sprite();
ball.diameter = 50;
ball.y = -70;

let floor = new Sprite();
floor.y = 90;
floor.w = 230;
floor.h = 5;
floor.physics = STATIC;
```
* I also learned how to create sprites and change different aspects of them such as there color size and shape. Here is an example of how one looks:
```js
await Canvas(250, 100);

let sprite = new Sprite();
sprite.width = 50;
sprite.height = 50;
```
* 
### 11/7/26:
* I divided that I want ed to try out phaser because I feel like it might be easer for my project.
* I found this code on a redit post for phaser and it is just some very basic code that makes a box that you can move around.
* here is the code:
```js
let player, cursors;

const config = {
  type: Phaser.AUTO,
  width: 600,
  height: 400,
  backgroundColor: '#222222',
  scene: { create: create, update: update }
};

new Phaser.Game(config);

// Runs once when the game starts
function create() {
  this.add.text(10, 10, 'Use the arrow keys', { color: '#ffffff' });
  player = this.add.rectangle(300, 200, 50, 50, 0x00ff88);
  cursors = this.input.keyboard.createCursorKeys();
}

// Runs every frame (about 60 times per second)
function update() {
  if (cursors.left.isDown)  player.x -= 4;
  if (cursors.right.isDown) player.x += 4;
  if (cursors.up.isDown)    player.y -= 4;
  if (cursors.down.isDown)  player.y += 4;
}
```
* What this does is it creates a block then using different aspects of phaser such as ```scene``` and the ```this.input.keyboard.createCursorKeys``` makes it move around. All the if statements at the end diside how fast the block is moving around. The way they chose how fast its moving is though the amount of pixels its able to cover in a given time. Its kind of like Miles per hour but for pixels.

* I also watched this [video](https://www.youtube.com/watch?v=jHTRu4iNTcA); it gave a good introduction to phaser and they are the same people who have this big website that is a really good teaching on how to use Phaser. 


<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
### 11/22/26:
* Two weeks ago i learned how to move things around and create the backbone of a game with Phaser. For my project, I need to be able to make things accelerate downward so they fall. First, I have to figure out if this is even possible.
* The answer to if it is even possible is yes, and it's actually very simple. Here is the code that I found that demonstrates gravity:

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
* It's actually quite simple how the gravity works; they use ```let gravity = 0.5;```, ```1speed += gravity;```
 and ```y += speed;```.
* The ```let gravity = 0.5;``` is just assining .5 to the varible gravity.
* The ```1speed += gravity;``` is what actually makes it accelerate as it moves.
* The ```y += speed;``` tells it to move the squar down by that much.

* My next plan is to make a lot of these flailing things but in all different shapes and sizes. I wonder if it would be easier to make the fruits that will have to fall in the code, or to import an image.
* After asking a previous SEP student who was also on the cross country team when I was in freshman year, he recommended just importing the fruit because it would be difficult to make it in the code.

### 12/4/26:
I have continude to lean about things that i think would be useful for my prject. I have now larned how to make a socre bord. i was looking thorugh [phaser.io](https://phaser.io/tutorials/making-your-first-phaser-3-game/part9) becsue they have a learning section that takes you though each part of a simple game. this is the code on how you make a score bord:
```js
var score = 0;
var scoreText;
```
Here you are just declaring the variable, you want the socre to start at 0 thats why it is equal to 0. here is the rest of the code:
```js
function collectStar (player, star)
{
    star.disableBody(true, true);

    score += 10;
    scoreText.setText('Score: ' + score);
}
```
This code actualy realts to previos code for the game and has to do with when the player gets a star. The ```socre +=10;``` just adds ten to the socre every time the player goes over a star. The ```star.disableBody(true, true);``` makes the star dissaper when you go over it. The first ture makes it so you cant interact with it again and the second makes it so it goes inviable so you dont see it any more. The ```scoreText.setText('Score: ' score);``` updates the socre to shwo the new one.


### 12/12/26:
Now I want to learn how to how to make a character have lives or lose a life when they run into a bad guy. this is what the code should look like to do this:
```js
this.physics.add.overlap(
    this.player,
    this.enemies,
    this.hitEnemy,
    null,
    this
);
```
* The .overlap detects when they overlap or the collision.
* hitEnemy() runs.
* this.lives removes a life.
* if (this.lives <= 0) checks if the player has lost all their lives.
     All of this comes to gether to make it so if a the plyer runs over a bad guy they lose a life and if they lose all there lives the game is over.



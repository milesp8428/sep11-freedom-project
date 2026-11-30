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

### 11/30/26:
I continued to use Phaser to see how I could apply it to my project. i wanted to fuiger out what i needed to do next so i could know what to work on. previosly i learned how to make somtign fall with gravty. i was also thinking about adding somthing at talks about gravity in the actall game. this is some code i found that is very simmaler to what i am trying to make:
```js <!DOCTYPE html>
<html>
<head><meta charset="utf-8"><title>Phaser 2D Dodge</title>
<style>body{margin:0;background:#111;display:grid;place-items:center;height:100vh}</style>
</head>
<body>
<script src="https://cdn.jsdelivr.net/npm/phaser@3.80.1/dist/phaser.min.js"></script>
<script>
const W = 800, H = 600, SPEED = 220, START_LIVES = 3;

class MainScene extends Phaser.Scene {
  constructor() { super('main'); }

  create() {
    this.lives = START_LIVES;
    this.invuln = false;

    this.physics.world.setBounds(0, 0, W, H);

    // Player
    this.player = this.add.rectangle(W / 2, H / 2, 32, 32, 0x4fc3f7);
    this.physics.add.existing(this.player);
    this.player.body.setCollideWorldBounds(true);

    // Obstacles (static)
    this.obstacles = this.physics.add.staticGroup();
    [[150, 150, 120, 20], [650, 150, 20, 120], [400, 450, 200, 20], [150, 450, 20, 120]]
      .forEach(([x, y, w, h]) => {
        const r = this.add.rectangle(x, y, w, h, 0xff5555);
        this.physics.add.existing(r, true);
        this.obstacles.add(r);
      });

    this.physics.add.collider(this.player, this.obstacles, this.hit, null, this);

    // Controls
    this.keys = this.input.keyboard.addKeys('UP,DOWN,LEFT,RIGHT,W,A,S,D');

    this.hud = this.add.text(12, 12, '', { fontSize: '22px', color: '#fff' });
    this.updateHud();
  }

  hit() {
    if (this.invuln) return;
    this.lives--;
    this.updateHud();

    if (this.lives <= 0) {
      this.player.body.setVelocity(0);
      this.add.text(W / 2, H / 2, 'Game Over\nClick to restart', {
        fontSize: '32px', color: '#fff', align: 'center'
      }).setOrigin(0.5);
      this.input.once('pointerdown', () => this.scene.restart());
      return;
    }

    // brief invulnerability + flash
    this.invuln = true;
    this.tweens.add({ targets: this.player, alpha: 0.2, duration: 100, yoyo: true, repeat: 4,
      onComplete: () => { this.player.alpha = 1; this.invuln = false; } });
  }

  updateHud() {
    this.hud.setText('Lives: ' + '♥'.repeat(Math.max(this.lives, 0)));
  }

  update() {
    const k = this.keys;
    let vx = 0, vy = 0;
    if (k.LEFT.isDown || k.A.isDown) vx -= 1;
    if (k.RIGHT.isDown || k.D.isDown) vx += 1;
    if (k.UP.isDown || k.W.isDown) vy -= 1;
    if (k.DOWN.isDown || k.S.isDown) vy += 1;

    const v = new Phaser.Math.Vector2(vx, vy).normalize().scale(SPEED);
    this.player.body.setVelocity(v.x, v.y);
  }
}

new Phaser.Game({
  type: Phaser.AUTO,
  width: W, height: H,
  backgroundColor: '#1e1e2e',
  physics: { default: 'arcade', arcade: { debug: false } },
  scene: MainScene
});
</script>
</body>
</html>
```
This code has very similar stuff to what I want to make, so I can apply it.

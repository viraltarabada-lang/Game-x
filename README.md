<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Flappy Bird Clone</title>
<style>
body{
  margin:0;
  background:#70c5ce;
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
}
canvas{
  background:#70c5ce;
  border:3px solid #000;
}
</style>
</head>

<body>

<canvas id="game" width="400" height="600"></canvas>

<script>

const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let bird = {
  x:80,
  y:200,
  width:30,
  height:30,
  gravity:0.5,
  lift:-8,
  velocity:0
};

let pipes = [];
let frame = 0;
let score = 0;

document.addEventListener("touchstart", flap);
document.addEventListener("keydown", flap);

function flap(){
  bird.velocity = bird.lift;
}

function createPipe(){
  let gap = 150;
  let top = Math.random()*300 + 20;

  pipes.push({
    x:400,
    top:top,
    bottom:top+gap,
    width:50
  });
}

function update(){

  bird.velocity += bird.gravity;
  bird.y += bird.velocity;

  if(frame % 90 === 0){
    createPipe();
  }

  for(let i=0;i<pipes.length;i++){
    let p = pipes[i];
    p.x -= 2;

    if(bird.x < p.x + p.width &&
       bird.x + bird.width > p.x &&
       (bird.y < p.top || bird.y + bird.height > p.bottom)){
        resetGame();
    }

    if(p.x + p.width < 0){
      pipes.splice(i,1);
      score++;
    }
  }

  if(bird.y + bird.height > canvas.height || bird.y < 0){
    resetGame();
  }

}

function draw(){

  ctx.clearRect(0,0,canvas.width,canvas.height);

  ctx.fillStyle="yellow";
  ctx.fillRect(bird.x,bird.y,bird.width,bird.height);

  ctx.fillStyle="green";
  for(let p of pipes){
    ctx.fillRect(p.x,0,p.width,p.top);
    ctx.fillRect(p.x,p.bottom,p.width,canvas.height);
  }

  ctx.fillStyle="black";
  ctx.font="30px Arial";
  ctx.fillText("Score: "+score,10,40);

}

function resetGame(){
  bird.y = 200;
  bird.velocity = 0;
  pipes = [];
  score = 0;
}

function gameLoop(){
  update();
  draw();
  frame++;
  requestAnimationFrame(gameLoop);
}

gameLoop();

</script>

</body>
</html>

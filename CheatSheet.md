Cheat Sheet

Javascript:
<canvas id="art" width="400" height="400" style="background: black"></canvas>
<script>
let canvas = document.getElementById("art")
let brush = canvas.getContext("2d")
let x = 200
let y = 200 
function draw() {
    brush.clearRect(0, 0, 400, 400)
    brush.fillStyle="#e4200b"
    brush.beginPath()
    brush.arc(x, y, 50, 0, Math.PI *2)
    brush.fill()
    requestAnimationFrame(draw)
}

function onMouse(event) {
    x = event.offsetX
    y = event.offsetY
}
canvas.addEventListener("mousemove", onMouse)
draw()
</script>

* doing something → ( )
* setting a value → =

canvas.addEventListener("mousemove", onMouse)

JavaScript names are case-sensitive: offsetX, not OffsetX."

Quotes: a word the browser already knows ("mousemove", "art", "#e4002b").
No quotes: a name you made up (onMouse, brush, x)
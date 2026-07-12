<!DOCTYPE html>
<html lang="es"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Una carta para ti ❤️</title>
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
body{margin:0;background:linear-gradient(180deg,#ffd6e7,#fff5f8);font-family:Poppins,sans-serif;color:#5b2b39}
.bg{position:fixed;inset:0;overflow:hidden;pointer-events:none}
.heart{position:absolute;bottom:-30px;font-size:20px;animation:up linear infinite;color:#ff5f8f}
@keyframes up{to{transform:translateY(-110vh);opacity:0}}
.paper{max-width:900px;margin:40px auto;background:#fffefc;padding:55px;border-radius:18px;box-shadow:0 15px 40px rgba(0,0,0,.15)}
h1{font-family:"Great Vibes";font-size:72px;text-align:center;color:#d6336c;margin:10px}
h2{text-align:center;font-weight:400;margin-top:0}
p{font-size:19px;line-height:1.95;text-align:justify}
.final{font-family:"Great Vibes";font-size:46px;text-align:center;color:#d6336c;margin-top:35px}
</style></head><body>
<div class="bg" id="bg"></div>
<div class="paper">
<h1>Para el amor de mi vida ❤️</h1>
<h2>Una carta escrita desde mi corazón</h2>

<p>Hola, mi vida. Si estás leyendo esto es porque quería regalarte algo diferente. No flores que algún día se marchiten, ni un regalo que con el tiempo deje de usarse, sino unas palabras que siempre puedas volver a leer. Quería que supieras, de una forma especial, todo lo que significas para mí.</p>

<p>Hay personas que llegan a nuestra vida y la cambian sin hacer ruido. Tú eres una de ellas. Poco a poco te fuiste convirtiendo en alguien indispensable para mí. Me encanta tu sonrisa, porque incluso cuando no puedo verla en persona, solo imaginarla consigue alegrarme el día. Me encanta tu forma de ser, tu manera de hablar, de reír, de emocionarte y de hacer especiales las cosas más simples.</p>

<p>También amo tu corazón. Amo que seas auténtica, que tengas sueños, metas y una personalidad tan bonita. Me haces sentir escuchado, comprendido y querido. Contigo aprendí que el amor no siempre necesita estar cerca físicamente para sentirse; a veces basta un mensaje, una llamada o pensar en la otra persona para sonreír sin darte cuenta.</p>

<p>Estos días en los que estás lejos me han hecho valorar todavía más cada momento contigo. Te extraño, claro que sí, pero ese sentimiento también me recuerda lo mucho que significas para mí. Extraño imaginar que puedo abrazarte, caminar contigo, reírnos por tonterías y seguir creando recuerdos que algún día contaremos con una sonrisa.</p>

<p>Gracias por cada palabra bonita, por tu paciencia, por los momentos felices y también por enseñarme que una relación se construye con cariño, confianza y respeto. Gracias por ser tú. Nunca dejes de ser esa persona que ilumina la vida de quienes tienen la suerte de conocerte.</p>

<p>No sé qué nos traerá el futuro, pero sí sé lo que deseo. Quiero seguir celebrando tus logros, apoyarte cuando tengas un día difícil, escucharte cuando necesites desahogarte y recordar siempre que somos un equipo. Quiero ser alguien que sume paz a tu vida y que te recuerde todos los días lo valiosa que eres.</p>

<p>Si alguna vez dudas de lo mucho que te quiero, vuelve a esta carta. Aquí dejé un pedacito de mi corazón para ti. Cada línea fue escrita pensando en la mujer que tanto admiro y que ocupa un lugar enorme en mi vida. Eres una persona maravillosa y me siento muy afortunado de compartir este camino contigo.</p>

<p>Ojalá pronto pueda cambiar todas estas palabras por un abrazo largo, de esos que hacen sentir que el tiempo se detiene. Hasta que llegue ese momento, quiero que recuerdes algo muy sencillo: te elijo hoy, mañana y todas las veces que la vida me permita hacerlo.</p>

<div class="final">
Con todo mi amor,<br>
<b>Tu amorcito ❤️</b><br><br>
Te amo infinitamente.
</div>
</div>
<script>
setInterval(()=>{
 let h=document.createElement('div');
 h.className='heart';
 h.textContent='❤';
 h.style.left=Math.random()*100+'vw';
 h.style.fontSize=(18+Math.random()*20)+'px';
 h.style.animationDuration=(5+Math.random()*5)+'s';
 document.getElementById('bg').appendChild(h);
 setTimeout(()=>h.remove(),10000);
},180);
</script>
</body></html>

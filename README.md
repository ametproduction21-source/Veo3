<!DOCTYPE html>
<html lang="mk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Image to Video Online</title>
<style>
body { font-family: Arial, sans-serif; background: #f0f2f5; display: flex; flex-direction: column; align-items: center; padding: 20px; }
h1 { margin-bottom: 20px; }
#canvas { border: 1px solid #ccc; background: #000; }
#controls { margin-top: 15px; display: flex; flex-direction: column; gap: 10px; width: 90%; max-width: 500px; }
input, button { padding: 10px; border-radius: 5px; border: 1px solid #ccc; width: 100%; }
button { background-color: #007bff; color: white; border: none; cursor: pointer; }
a { margin-top: 10px; }
</style>
</head>
<body>

<h1>Image to Video Online</h1>
<canvas id="canvas" width="480" height="270"></canvas>

<div id="controls">
    <input type="file" id="imageInput" accept="image/*">
    <input type="text" id="textOverlay" placeholder="Tekst za video (Macedonian)">
    <input type="file" id="audioInput" accept="audio/*">
    <button onclick="generateVideo()">Generiraj Video</button>
    <a id="downloadLink" style="display:none;">Preuzmi Video</a>
</div>

<script>
const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');
let image = null;
let audioFile = null;

document.getElementById('imageInput').addEventListener('change', e => {
    const file = e.target.files[0];
    if(!file) return;
    const reader = new FileReader();
    reader.onload = () => {
        image = new Image();
        image.onload = () => drawCanvas();
        image.src = reader.result;
    };
    reader.readAsDataURL(file);
});

document.getElementById('audioInput').addEventListener('change', e => {
    audioFile = e.target.files[0];
});

function drawCanvas(text='') {
    ctx.clearRect(0,0,canvas.width,canvas.height);
    if(image) ctx.drawImage(image, 0,0,canvas.width,canvas.height);
    if(text){
        ctx.fillStyle = 'white';
        ctx.font = '24px Arial';
        ctx.fillText(text, 10, 40);
    }
}

async function generateVideo(){
    const overlayText = document.getElementById('textOverlay').value;
    drawCanvas(overlayText);

    const stream = canvas.captureStream(30); // 30 fps
    const mediaRecorder = new MediaRecorder(stream, { mimeType: 'video/webm' });
    const chunks = [];

    mediaRecorder.ondataavailable = e => { if(e.data.size > 0) chunks.push(e.data); };
    mediaRecorder.start();

    // Snimaj 3 sekundi
    await new Promise(r => setTimeout(r, 3000));
    mediaRecorder.stop();

    mediaRecorder.onstop = async () => {
        const blob = new Blob(chunks, { type: 'video/webm' });

        // Dodavanje audio
        if(audioFile){
            const audioBuffer = await audioFile.arrayBuffer();
            const audioBlob = new Blob([audioBuffer], { type: audioFile.type });
            // Za offline / client-side: Audio i video ke ostanat separate, da se spoi treba server-side ili ffmpeg.wasm
            // Za prost primer preuzmi WebM video bez audio
        }

        const url = URL.createObjectURL(blob);
        const link = document.getElementById('downloadLink');
        link.href = url;
        link.download = 'video.webm';
        link.style.display = 'block';
        link.innerText = "Preuzmi Video";
    };
}
</script>

</body>
</html>


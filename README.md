<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>착시 패턴</title>
  <style>
    body {
      padding: 20px;
      background: #f5f5f5;
      font-family: Arial, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    
    h1 {
      text-align: center;
      color: #333;
      margin-bottom: 20px;
    }
    
    .controls {
      background: white;
      padding: 20px 30px;
      border-radius: 12px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.1);
      margin-bottom: 20px;
      display: flex;
      gap: 25px;
      align-items: center;
      flex-wrap: wrap;
      justify-content: center;
      max-width: 800px;
    }
    
    .control-group {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }
    
    label {
      font-weight: bold;
      color: #555;
      font-size: 14px;
    }
    
    input[type="color"] {
      width: 50px; height: 40px;
      border: none; cursor: pointer; background: none;
    }

    input[type="range"] {
      width: 150px; cursor: pointer;
    }
    
    canvas {
      display: block;
      margin-bottom: 20px;
      background: white;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
      max-width: 100%; height: auto;
    }
    
    .buttons {
      display: flex; gap: 15px;
    }
    
    button {
      padding: 12px 30px;
      font-size: 16px;
      border: none; border-radius: 8px;
      cursor: pointer; font-weight: bold;
      transition: transform 0.1s;
    }
    button:active { transform: scale(0.98); }
    
    .reset-btn { background: #FF9F43; color: white; }
    .reset-btn:hover { background: #E68A30; }
    
  </style>
</head>
<body>

  <h1>착시 패턴</h1>
  
  <div class="controls">
    <div class="control-group">
      <label>삼각형</label>
      <input type="color" id="colorBeige" value="#dadcc6">
    </div>
    <div class="control-group">
      <label>원</label>
      <input type="color" id="colorGreen" value="#88948b">
    </div>
    <div class="control-group">
      <label>십자가</label>
      <input type="color" id="colorDark" value="#54555b">
    </div>

    <div class="control-group">
      <label>패턴 크기 조절</label>
      <input type="range" id="scaleControl" min="0.1" max="0.9" step="0.05" value="0.4">
    </div>
  </div>
  
  <canvas id="myCanvas" width="800" height="800"></canvas>
  
  <div class="buttons">
    <button class="reset-btn" onclick="resetPattern()">🔄 초기화</button>
  </div>

  <script>
    const canvas = document.getElementById('myCanvas');
    const ctx = canvas.getContext('2d');
    
    const DEFAULT_BEIGE = "#dadcc6";
    const DEFAULT_GREEN = "#88948b";
    const DEFAULT_DARK = "#54555b";
    const DEFAULT_SCALE = "0.4";

    drawPattern();

    function resetPattern() {
      document.getElementById('colorBeige').value = DEFAULT_BEIGE;
      document.getElementById('colorGreen').value = DEFAULT_GREEN;
      document.getElementById('colorDark').value = DEFAULT_DARK;
      document.getElementById('scaleControl').value = DEFAULT_SCALE;
      drawPattern();
    }

    function drawPattern() {
      const C_BEIGE = document.getElementById('colorBeige').value;
      const C_GREEN = document.getElementById('colorGreen').value;
      const C_DARK = document.getElementById('colorDark').value;
      const scaleVal = parseFloat(document.getElementById('scaleControl').value);

      ctx.clearRect(0, 0, canvas.width, canvas.height);
      
      const originalSize = 600; 
      const gridSize = originalSize * scaleVal * 0.95; 
      
      if (gridSize < 50) return; 

      const cols = Math.ceil(canvas.width / gridSize) + 1;
      const rows = Math.ceil(canvas.height / gridSize) + 1;

      for (let y = 0; y < rows; y++) {
        for (let x = 0; x < cols; x++) {
            
            ctx.save();
            
            const posX = (x * gridSize) - (gridSize * 0.2);
            const posY = (y * gridSize) - (gridSize * 0.2);
            
            ctx.translate(posX, posY);
            
            if ((x + y) % 2 !== 0) {
                ctx.rotate(45 * Math.PI / 180); 
            } else {
                ctx.rotate(0); 
            }

            ctx.scale(scaleVal, scaleVal);

            drawConcaveTriangles(C_BEIGE);
            drawGreenCircles(C_GREEN);
            drawDarkConnector(C_DARK);

            ctx.restore();
        }
      }
    }
    
    // ★ 수정된 함수: 삼각형 형태 변경 ★
    function drawConcaveTriangles(color) {
        ctx.fillStyle = color;
        for (let i = 0; i < 4; i++) {
            ctx.save();
            ctx.rotate((45 + i * 90) * Math.PI / 180);
            ctx.beginPath();
            
            // 1. 시작점 (중심 쪽 뾰족한 끝)
            ctx.moveTo(0, 40); 

            // 2. 오른쪽 변
            // 조절점 x를 40에서 30으로 줄여서 더 안쪽으로 파이게 함
            // 끝점 x를 130에서 150으로 늘려서 너비를 넓힘
            ctx.quadraticCurveTo(30, 150, 150, 270);

            // 3. 바깥쪽 변 (가로 길이 늘어남)
            // 끝점 x좌표들이 ±130에서 ±150으로 변경됨
            ctx.quadraticCurveTo(0, 220, -150, 270);

            // 4. 왼쪽 변
            // 조절점 x를 -40에서 -30으로 줄여서 더 안쪽으로 파이게 함
            // 시작점 x가 -150으로 바뀜
            ctx.quadraticCurveTo(-30, 150, 0, 40);
            
            ctx.fill();
            ctx.restore();
        }
    }

    function drawGreenCircles(color) {
        ctx.fillStyle = color;
        const r = 70; 
        const d = 140; 

        drawCircle(0, 0, r);        
        drawCircle(0, -d, r);       
        drawCircle(0, d, r);        
        drawCircle(-d, 0, r);       
        drawCircle(d, 0, r);        
    }

    function drawDarkConnector(color) {
        ctx.fillStyle = color;
        ctx.strokeStyle = color;
        const lineLen = 50; 
        const dotDist = 50; 
        const dotR = 12;    

        ctx.lineWidth = 12;
        ctx.lineCap = "round";
        ctx.beginPath();
        ctx.moveTo(-lineLen, 0); ctx.lineTo(lineLen, 0);
        ctx.moveTo(0, -lineLen); ctx.lineTo(0, lineLen);
        ctx.stroke();

        drawCircle(0, -dotDist, dotR);
        drawCircle(0, dotDist, dotR);
        drawCircle(-dotDist, 0, dotR);
        drawCircle(dotDist, 0, dotR);
        drawCircle(0, 0, dotR); 
    }

    function drawCircle(x, y, r) {
        ctx.beginPath();
        ctx.arc(x, y, r, 0, Math.PI * 2);
        ctx.fill();
    }

    document.getElementById('scaleControl').addEventListener('input', drawPattern);
    document.querySelectorAll('input[type="color"]').forEach(input => {
        input.addEventListener('input', drawPattern);
    });

  </script>

</body>
</html># test1201

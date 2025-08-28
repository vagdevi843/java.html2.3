<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SVG Drawing Tool</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
    }
    #toolbar {
      margin-bottom: 15px;
    }
    button {
      margin-right: 10px;
      padding: 6px 12px;
      border: none;
      border-radius: 6px;
      background: #3498db;
      color: white;
      cursor: pointer;
    }
    button.active {
      background: #2ecc71;
    }
    svg {
      border: 2px solid #333;
      background: #fafafa;
      width: 100%;
      height: 500px;
      cursor: crosshair;
    }
  </style>
</head>
<body>
  <h2>SVG Drawing Tool</h2>
  <div id="toolbar">
    <button data-shape="rect" class="active">Rectangle</button>
    <button data-shape="circle">Circle</button>
    <button data-shape="line">Line</button>
  </div>

  <svg id="canvas"></svg>

  <script>
    const canvas = document.getElementById("canvas");
    const buttons = document.querySelectorAll("#toolbar button");
    let currentShape = "rect";
    let drawing = false;
    let startX, startY, element;

    // Toolbar shape selection
    buttons.forEach(btn => {
      btn.addEventListener("click", () => {
        buttons.forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        currentShape = btn.dataset.shape;
      });
    });

    // Start drawing
    canvas.addEventListener("mousedown", e => {
      drawing = true;
      startX = e.offsetX;
      startY = e.offsetY;

      if (currentShape === "rect") {
        element = document.createElementNS("http://www.w3.org/2000/svg", "rect");
        element.setAttribute("x", startX);
        element.setAttribute("y", startY);
        element.setAttribute("width", 0);
        element.setAttribute("height", 0);
        element.setAttribute("fill", "rgba(52,152,219,0.3)");
        element.setAttribute("stroke", "#3498db");
      } else if (currentShape === "circle") {
        element = document.createElementNS("http://www.w3.org/2000/svg", "circle");
        element.setAttribute("cx", startX);
        element.setAttribute("cy", startY);
        element.setAttribute("r", 0);
        element.setAttribute("fill", "rgba(231,76,60,0.3)");
        element.setAttribute("stroke", "#e74c3c");
      } else if (currentShape === "line") {
        element = document.createElementNS("http://www.w3.org/2000/svg", "line");
        element.setAttribute("x1", startX);
        element.setAttribute("y1", startY);
        element.setAttribute("x2", startX);
        element.setAttribute("y2", startY);
        element.setAttribute("stroke", "#2ecc71");
        element.setAttribute("stroke-width", 2);
      }

      canvas.appendChild(element);
    });

    // Update drawing
    canvas.addEventListener("mousemove", e => {
      if (!drawing || !element) return;
      const currentX = e.offsetX;
      const currentY = e.offsetY;

      if (currentShape === "rect") {
        element.setAttribute("width", Math.abs(currentX - startX));
        element.setAttribute("height", Math.abs(currentY - startY));
        element.setAttribute("x", Math.min(currentX, startX));
        element.setAttribute("y", Math.min(currentY, startY));
      } else if (currentShape === "circle") {
        const radius = Math.sqrt(
          Math.pow(currentX - startX, 2) + Math.pow(currentY - startY, 2)
        );
        element.setAttribute("r", radius);
      } else if (currentShape === "line") {
        element.setAttribute("x2", currentX);
        element.setAttribute("y2", currentY);
      }
    });

    // Finish drawing
    canvas.addEventListener("mouseup", () => {
      drawing = false;
      element = null;
    });
  </script>
</body>
</html>

# practicle-2.1
Live Character Counter for Textarea
<img width="527" height="520" alt="Screenshot 2025-09-08 114650" src="https://github.com/user-attachments/assets/2ff943a8-5c24-40bc-a7ca-019cc98bec18" />
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Live Character Counter</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      margin: 20px;
    }

    .container {
      width: 500px;
      border: 2px solid black;
      padding: 10px;
      margin-bottom: 20px;
    }

    h2 {
      font-size: 20px;
      margin-bottom: 10px;
    }

    textarea {
      width: 100%;
      height: 100px;
      padding: 10px;
      font-size: 16px;
      resize: none;
      border: 1px solid gray;
    }

    p {
      margin-top: 10px;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <div class="container">
    <h2>Live Character Counter</h2>
    <textarea id="textarea1" placeholder="Start typing..."></textarea>
    <p>Characters: <span id="count1">0</span></p>
  </div>

  <div class="container">
    <h2>Live Character Counter</h2>
    <textarea id="textarea2" placeholder="Start typing...">Hello from ByteXL</textarea>
    <p>Characters: <span id="count2">17</span></p>
  </div>

  <script>
    // Function to update character count
    function updateCount(textareaId, countId) {
      const textarea = document.getElementById(textareaId);
      const countSpan = document.getElementById(countId);

      textarea.addEventListener("input", () => {
        countSpan.textContent = textarea.value.length;
      });
    }

    // Initialize counters for both textareas
    updateCount("textarea1", "count1");
    updateCount("textarea2", "count2");
  </script>

</body>
</html>

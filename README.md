<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Random Quote Generator</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: linear-gradient(135deg, #89f7fe, #66a6ff);
      margin: 0;
    }

    .container {
      background: #fff;
      border-radius: 20px;
      box-shadow: 0 4px 20px rgba(0,0,0,0.1);
      padding: 30px;
      text-align: center;
      width: 90%;
      max-width: 400px;
    }

    h1 {
      font-size: 1.5em;
      margin-bottom: 15px;
      color: #333;
    }

    p {
      font-size: 1.1em;
      color: #555;
      margin-bottom: 10px;
    }

    .author {
      font-style: italic;
      color: #888;
      margin-bottom: 20px;
    }

    button {
      background-color: #66a6ff;
      color: white;
      border: none;
      border-radius: 30px;
      padding: 10px 20px;
      cursor: pointer;
      font-size: 1em;
      transition: background-color 0.3s ease;
    }

    button:hover {
      background-color: #4d8af0;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Random Quote</h1>
    <p id="quote">"Loading quote..."</p>
    <p id="author" class="author">- Author</p>
    <button onclick="newQuote()">New Quote</button>
  </div>

  <script>
    const quotes = [
      { text: "The best way to get started is to quit talking and begin doing.", author: "Walt Disney" },
      { text: "Don’t let yesterday take up too much of today.", author: "Will Rogers" },
      { text: "It’s not whether you get knocked down, it’s whether you get up.", author: "Vince Lombardi" },
      { text: "If you are working on something exciting, it will keep you motivated.", author: "Steve Jobs" },
      { text: "Success is not in what you have, but who you are.", author: "Bo Bennett" },
      { text: "Your time is limited, don’t waste it living someone else’s life.", author: "Steve Jobs" },
      { text: "Dream big and dare to fail.", author: "Norman Vaughan" },
      { text: "Act as if what you do makes a difference. It does.", author: "William James" }
    ];

    function newQuote() {
      const randomIndex = Math.floor(Math.random() * quotes.length);
      const quote = quotes[randomIndex];
      document.getElementById("quote").textContent = `"${quote.text}"`;
      document.getElementById("author").textContent = `- ${quote.author}`;
    }

    // Show a quote when the app loads
    window.onload = newQuote;
  </script>
</body>
</html>

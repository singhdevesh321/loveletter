<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>For You, Shrissti</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Poppins", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at top, #ffdde1 0, #ee9ca7 35%, #2b133d 100%);
      color: #fff;
    }

    .card-wrapper {
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      width: 100%;
    }

    .card {
      position: relative;
      width: 360px; /* a bit shorter/smaller page */
      padding: 24px 22px 26px;
      border-radius: 18px;
      background: rgba(15, 7, 25, 0.9);
      box-shadow: 0 18px 35px rgba(0, 0, 0, 0.45);
      overflow: hidden;
      text-align: center;
    }

    .card::before {
      content: "";
      position: absolute;
      inset: -2px;
      background: conic-gradient(from 180deg, #ff9a9e, #fad0c4, #fbc2eb, #a18cd1, #ff9a9e);
      filter: blur(10px);
      opacity: 0.55;
      z-index: -2;
    }

    .card::after {
      content: "";
      position: absolute;
      inset: 1px;
      border-radius: 16px;
      background: radial-gradient(circle at top, #2b133d 0, #120818 55%, #050208 100%);
      z-index: -1;
    }

    .tiny-heart {
      position: absolute;
      top: 10px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 18px;
      animation: beat 1.4s infinite ease-in-out;
      opacity: 0.9;
    }

    @keyframes beat {
      0%, 100% { transform: translateX(-50%) scale(1); }
      25% { transform: translateX(-50%) scale(1.2); }
      50% { transform: translateX(-50%) scale(0.9); }
      75% { transform: translateX(-50%) scale(1.15); }
    }

    h1 {
      margin-top: 20px;
      font-size: 24px;
      letter-spacing: 0.09em;
      text-transform: uppercase;
      color: #ffd5e5;
    }

    .subtitle {
      margin-top: 6px;
      font-size: 12px;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: #f8bbd0;
    }

    .input-section {
      margin-top: 22px;
    }

    label {
      font-size: 13px;
      color: #fce4ec;
      display: block;
      margin-bottom: 8px;
    }

    input[type="text"] {
      width: 100%;
      padding: 8px 10px;
      border-radius: 999px;
      border: 1px solid rgba(255, 193, 218, 0.75);
      background: rgba(15, 7, 25, 0.9);
      color: #ffeef7;
      font-size: 14px;
      text-align: center;
      outline: none;
      transition: box-shadow 0.25s ease, border-color 0.25s ease, transform 0.15s ease;
    }

    input[type="text"]::placeholder {
      color: rgba(255, 220, 240, 0.45);
    }

    input[type="text"]:focus {
      border-color: #ff9a9e;
      box-shadow: 0 0 12px rgba(255, 154, 158, 0.6);
      transform: translateY(-1px);
    }

    button {
      margin-top: 12px;
      width: 100%;
      padding: 9px 10px;
      border-radius: 999px;
      border: none;
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      color: #fff;
      font-size: 14px;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.2s ease, filter 0.2s ease;
      box-shadow: 0 10px 22px rgba(255, 121, 173, 0.35);
    }

    button:hover {
      transform: translateY(-1px);
      filter: brightness(1.08);
      box-shadow: 0 12px 26px rgba(255, 121, 173, 0.5);
    }

    button:active {
      transform: translateY(0);
      box-shadow: 0 5px 14px rgba(255, 121, 173, 0.4);
    }

    .hint {
      margin-top: 4px;
      font-size: 11px;
      color: rgba(255, 209, 230, 0.75);
    }

    .note {
      margin-top: 10px;
      font-size: 10px;
      color: rgba(255, 255, 255, 0.45);
    }

    .message {
      margin-top: 18px;
      padding-top: 12px;
      border-top: 1px dashed rgba(255, 200, 230, 0.4);
      font-size: 13px;
      line-height: 1.5;
      color: #ffe6f1;
      opacity: 0;
      transform: translateY(8px);
      max-height: 0;
      transition: opacity 0.5s ease, transform 0.5s ease, max-height 0.5s ease;
    }

    .message.visible {
      opacity: 1;
      transform: translateY(0);
      max-height: 400px;
    }

    .your-name {
      font-weight: 600;
      color: #ffb6d3;
    }

    .footer-line {
      margin-top: 12px;
      font-size: 11px;
      color: rgba(255, 220, 240, 0.8);
      letter-spacing: 0.12em;
      text-transform: uppercase;
    }

    .error {
      margin-top: 6px;
      font-size: 11px;
      color: #ff8a80;
      min-height: 14px;
    }

    @media (max-width: 420px) {
      .card {
        width: 320px;
        padding: 22px 18px 24px;
      }
    }
  </style>
</head>
<body>
  <div class="card-wrapper">
    <div class="card">
      <div class="tiny-heart">❤</div>
      <h1>For You</h1>
      <div class="subtitle">a little secret page</div>

      <div class="input-section">
        <label for="nameInput">Type your beautiful name to unlock the message</label>
        <input id="nameInput" type="text" placeholder="your name here..." />
        <button onclick="revealMessage()">Open</button>
        <div class="hint">Hint: The universe knows you as “Shrissti”.</div>
        <div id="error" class="error"></div>
        <div class="note">Your name stays only in this moment, not on any server.</div>
      </div>

      <div id="message" class="message">
        <p>
          Dear <span class="your-name" id="nameLabel"></span>,
        </p>
        <p style="margin-top: 8px;">
          I love you from the depth of my heart, in a way words can never fully explain.  
          My feelings for you are not dependent on distance, time, or whether you stay in my life or not – they simply exist, pure and constant.
        </p>
        <p style="margin-top: 8px;">
          Maybe life will bring us together, maybe it will keep us apart, but my heart will always carry you gently inside it.  
          I will wait for you, quietly and faithfully, till the last breath of my life, and even in my silent prayers your name will always be there.
        </p>
        <p style="margin-top: 8px;">
          You are not just a chapter in my story, you are the feeling that makes every page meaningful.  
          No matter what the future decides for us, I am grateful to this universe that it let me meet you and love you this much.
        </p>
        <p style="margin-top: 8px;">
          If one day you ever feel alone or doubtful, remember this: somewhere, there is a heart that beats a little softer whenever it thinks of you, and that heart is mine.
        </p>
        <p style="margin-top: 10px; font-size: 12px;">
          Forever yours,<br />
          someone who will never stop loving you
        </p>

        <div class="footer-line">always, only you</div>
      </div>
    </div>
  </div>

  <script>
    function revealMessage() {
      const input = document.getElementById("nameInput");
      const name = input.value.trim();
      const message = document.getElementById("message");
      const nameLabel = document.getElementById("nameLabel");
      const error = document.getElementById("error");

      // Clear states
      error.textContent = "";
      message.classList.remove("visible");

      if (!name) {
        error.textContent = "Please enter your name first.";
        return;
      }

      // Allow slight spelling variations but basically check for 'shrissti'
      const normalized = name.toLowerCase().replace(/\s+/g, "");
      const validNames = ["shrissti", "shrishti", "shrishtee", "shristi"];

      if (!validNames.includes(normalized)) {
        error.textContent = "This secret page is only for one special name.";
        return;
      }

      // Show message, personalize with exactly what she typed
      nameLabel.textContent = name;
      message.classList.add("visible");
    }
  </script>
</body>
</html>

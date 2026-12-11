
<!DOCTYPE html>
<html>
<head>
    <title>Greeting Chatbot</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: lightblue;
            padding: 40px;
        }
        .chat {
            background: white;
            padding: 25px;
            border-radius: 15px;
        }
        input {
            padding: 10px;
        }
        button {
            padding: 10px;
            background: blue;
            color: white;
        }
    </style>
</head>
<body>

<div class="chat">
    <h2>Greeting Chatbot</h2>
    <p id="reply">Say Hi!</p>

    <input id="message" placeholder="Type here">
    <button onclick="reply()">Send</button>
</div>

<script>
function reply() {
    let msg = document.getElementById("message").value.toLowerCase();

    if (msg.includes("hi") || msg.includes("hello")) {
        document.getElementById("reply").innerHTML =
        "Hi Jayapriya! Welcome 😊";
    } else {
        document.getElementById("reply").innerHTML =
        "Sorry, I don't understand!";
    }
}
</script>

</body>
</html>


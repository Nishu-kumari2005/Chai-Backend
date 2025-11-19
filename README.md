🚀 Express Server Example

This is a simple Express.js server demonstrating routing, environment variable handling, and basic HTTP responses. The project uses a .env file to manage configuration values such as the server port.

⚙️ How Port Selection Works

This project contains two port values:

1. Port in .env file
PORT=4000

2. Port hardcoded inside index.js
const port = 4000;


However, the server is started using this line:

app.listen(process.env.PORT || port)

✔️ Meaning:

If .env contains PORT=5000, the server will use 5000, not 4000 from the code.

If .env does NOT contain a port, then it falls back to the port variable in the code (4000).

👉 So the .env port always takes priority.

This is useful because it allows:

Different ports for development, production, or deployment

Changing the port without modifying the source code

📜 Available Routes
Method	Route	Description
POST	/	Returns "Hello World!"
GET	/twitter	Returns "nishudotcom"
GET	/login	Returns a login message (HTML)
GET	/youtube	Returns a YouTube message (HTML)
console.log ("Welcome to Delijahchat ai"
console.log ("Created by Ogen Elijah"):
console.log ("Your ai is opening")
const botName = "OgenChat";

function replyToMessage(message) {
    message = message.toLowerCase();

    if (message.includes("hello")) {
        return "Hey! Welcome to OgenChat. How are you?";
    }

    if (message.includes("how are you")) {
        return "I'm doing great! How can I help you?";
    }

    if (message.includes("who are you")) {
        return "I'm OgenChat, your personal AI assistant!";
    }

    if (message.includes("bye")) {
        return "Goodbye! Talk to you soon!";
    }

    return "Interesting! Tell me more.";
}

console.log(botName + " is ready!");

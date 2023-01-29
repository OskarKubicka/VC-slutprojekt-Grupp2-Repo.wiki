# Creators and contributors

## Creators
<br><br>
**Oskar Kubricka** - Project leader and database JS build<br>
<br><br>
**Hampus** - JS developer<br>

```
<form>
        <form id="userForm">
            <p>Ange ett användarnamn samt ett meddelande som du vill skicka. För att ta bort meddelanden klickar du helt enkelt bara på dem.</p>
            <div id="message-input-header">
                <input id="username" placeholder="username"></input>
                <input id="username" placeholder="username" required></input>
            </div>
            <textarea id="text-input"></textarea>
            <button id="text-button" type="submit">Send</button>

            <textarea id="text-input" required></textarea>
            <button id="text-button" type="submit">Skicka</button>

        </form>


```
```
import { getDatabase, set, ref, push, update, onValue } from "https://www.gstatic.com/firebasejs/9.16.0/firebase-database.js";
import { getDatabase, set, ref, push, update, onValue, remove } from "https://www.gstatic.com/firebasejs/9.16.0/firebase-database.js";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

@@ -33,27 +33,18 @@ textBtn.addEventListener('click', createMessage);


function createMessage(event) {
  event.preventDefault();
  getTimestamp();
  //Kollar om användaren har fyllt i namn och ett meddelande
  let isFormValid = document.getElementById('userForm').checkValidity();
  if (!isFormValid) {
    document.getElementById('userForm').reportValidity();
  } else {

  const userText = textInput.value;
  const username = usernameInput.value;
    event.preventDefault();
    getTimestamp();

    const userText = textInput.value;
    const username = usernameInput.value;

  //user måste ange ett username och ett message
  if (username == "" && userText == "") {
    alert("Username required & message-box cannot be empty")
  }

  else if (username == "") {
    alert("Username required")
  }

  else if (userText == "") {
    alert("Message-box cannot be empty")
  }

  else {
    //Pushar message till databasen
    push(ref(db, "/"), {

@@ -81,6 +72,10 @@ onValue(ref(db, '/'), (snapshot) => {
    console.log(childKey, childData);
    const messageOutput = document.createElement('div');
    messageDiv.prepend(messageOutput);
    //Tar bort meddelanden som man klickar på
    messageOutput.addEventListener('click', ()=>{
      remove(ref(db, `${childKey}`));
    });
```
<br><br><br>
**Martin Bungner** - Overall CSS design<br>
```
*{
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    border: 0;
    outline: 0;
}

:root{
    --bgDarkPink: hsl(350, 100%, 90%, 0.8);
    --bgLight: hsl(0, 0%, 100%, 0.5);
}

body{
    background-color: var(--bgDarkPink);
    display: flex;
    flex-flow: row wrap;
    justify-content: center;
    align-content: center;
    padding-top: 1em;
}

article, div{
    margin: 1em;
    padding: 1em;
    border-radius: 10px 35px;
}

#input-container{
    background-color: var(--bgLight);
    height: 30vh;
    flex-basis: 80%;
}

#input-container h3{
    color: hsl(350, 90%, 70%, 0.8);
    padding: 0.5em;
    text-align: center;
}

#input-container form{
    display: flex;
    flex-flow: row wrap;
}

form label{
    flex-basis: 100%;
    padding-bottom: 0.2em;
}

form input, textarea{
    padding: 2px;
    border-radius: 10px;
}

#username-input{
    margin-bottom: 1em;
}

#text-input{
    width: 90%;
    height: 5em;
    overflow: scroll;
}

button{
    margin-left: 1em;
    margin-top: 3em;
    height: 2em;
}

#messageDiv{
    background-color: var(--bgLight);
    height: 55vh;
    flex-basis: 80%;
    overflow: scroll;
}
```
```
<body>
    <main>
        <article id="input-container">
            <h3>Ange ett användarnamn samt ett meddelande som du vill skicka. För att ta bort meddelanden klickar du på
                dem.</h3>
            <form>
                <label for="username-input">Alias:</label>
                <input id="username-input" placeholder="username"></input>
                <label for="text-input">Tanke:</label>
                <textarea id="text-input" placeholder="message"></textarea>
                <button id="text-button" type="submit">Skicka</button>
            </form>
        </article>
```

<br><br><br>
**Anton Petersson** - CSS Animations<br>

```

    }
    @keyframes popup {
    from { width: 0rem;}
    to {width: 20rem;}
  }

.message-card{
    background-color: hsl(0, 0%, 0%, 0.05);
    margin-top: 0.5rem;
    margin-bottom: 0.5rem;
    border: 0.01rem black solid;
    width: 20rem;
    animation: popup;
    animation-duration: 0.2s;
    border-radius: 10px;

}

p{
    font-family: 'Courier New', Courier, monospace
}
.username-par{
    color: black;
    font-size: 1rem;
    margin-top: 0.2;
    margin-bottom: 0.2;
    margin: 0.2rem;
    font-weight: bold;
}
.message-par{
    font-size: 0.8rem;
    margin: 0.2rem;
}
.time-stamp{
    font-size: 0.5rem;
    margin: 0.5rem;
    text-align: right;

}


```
```
//username in messageCard
    const usernamePar = document.createElement('p');
    messageOutput.appendChild(usernamePar);
    usernamePar.classList.add("username-par");
    //message in messageCard
    const messagePar = document.createElement('p');
    messageOutput.appendChild(messagePar);
    messagePar.classList.add("message-par");

    const timestampText = document.createElement('p');
    messageOutput.appendChild(timestampText);
    timestampText.classList.add("time-stamp");


    timestampText.innerText = childData.time;
    usernamePar.innerText = childData.name;
    messagePar.innerText = childData.message;
    messageOutput.classList.add("messageCard");


    messagePar.innerText = childData.name + ": " + childData.message;
    /* messagePar.innerText = childData.name + ": " + childData.message; */

  });
});
```

## Contributors

**[Astborg]** - Added animation on h3-element and send button<br>

```
"css/style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
```
```
       <h3 class="animate__animated animate__bounceInRight">Ange ett användarnamn samt ett meddelande som du vill skicka. För att ta bort meddelanden klickar du på  dem.</h3>
```



<br><br><br>



**[louisekanizsai]** - Gradient animation on input container<br>
```
@import url('https://fonts.googleapis.com/css?family=Raleway:200');

*{
   
    --borderWidth: 7px;
  position: relative;
  border-radius: var(--borderWidth);
}

#input-container::after {
    content: '';
  position: absolute;
  top: calc(-1 * var(--borderWidth));
  left: calc(-1 * var(--borderWidth));
  height: calc(100% + var(--borderWidth) * 2);
  width: calc(100% + var(--borderWidth) * 2);
  background: linear-gradient(60deg, #f79533, #f37055, #ef4e7b, #a166ab, #5073b8, #1098ad, #07b39b, #6fba82);
  border-radius: calc(2 * var(--borderWidth));
  z-index: -1;
  animation: animatedgradient 3s ease alternate infinite;
  background-size: 300% 300%;
}

@keyframes animatedgradient {
	0% {
		background-position: 0% 50%;
	}
	50% {
		background-position: 100% 50%;
	}
	100% {
		background-position: 0% 50%;
	}
}
```
<br><br><br>
**[Timearchitecht]** - Confirmbox with removal of messages, css button fix when onfocus + hide scroll etc..<br>
```
.message-card{
    width:fit-content
}

.message-par{
    display: inline-block;
}

#messageDiv{
    overflow-x: hidden; /* Hide horizontal scrollbar */
}

#text-input{
    height: 8rem;
    resize: horizontal;
    max-width: 75%;
}

#input-container{
    min-height: 18rem;
}

#text-button:focus,#text-button:active  {
    outline: .5rem solid white;
    color:white
}
```
```
 messageOutput.addEventListener('click', ()=>{
      if(confirm("ta bort meddelandet?"))  // confirmbox ifall de trycker ok så körs remove  -Alrik He
      remove(ref(db, `${childKey}`));
    });
```
<br><br><br>
**[Ignacio-cl]** - Hover effect on message box<br>
```
{
    "liveServer.settings.port": 5501
} 
```
```
/* Contributor: Ignacio */
.message-card:hover {
    transform: scale(1.01);
    background-color: #f79daf;
    color: hsl(0, 0%, 95%);
    rotate: -1.01deg;
}    
```
<br><br><br><br><br>
**[Elli2022]** - CSS styling on send button<br>
```
@@ -68,6 +68,10 @@ button{
   
    background-color: rgb(238, 77, 104);
    border-radius: 5px;
    padding: 5px;


```
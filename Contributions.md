# Creators and contributors

## Creators
**Oskar Kubricka** - Project leader and database JS build<br>
**Hampus** - JS developer<br>
**Martin Bugner** - Overall CSS design<br>
**Anton Petersson** - CSS Animations<br>

## Contributors
**[Astborg]** - Added animation on h3-element and send button<br>

```
"css/style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
```
```
       <h3 class="animate__animated animate__bounceInRight">Ange ett användarnamn samt ett meddelande som du vill skicka. För att ta bort meddelanden klickar du på  dem.</h3>
```


**[louisekanizsai]** - Gradient animation on input container<br>
**[Timearchitecht)** - Confirmbox with removal of messages, css button fix when onfocus + hide scroll etc..<br>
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
**[Ignacio-cl** - Hover effect on message box<br>
**[Elli2022]** - CSS styling on send button<br>
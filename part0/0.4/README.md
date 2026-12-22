# Exercise 0.4 – New note diagram

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note over browser: User writes a note and clicks Save

    browser->>server: POST /exampleapp/new_note
    Note right of browser: Form data contains the field "note"
    activate server
    Note over server: Creates a new note and adds it to the notes array
    server-->>browser: 302 Found, Location: /exampleapp/notes
    deactivate server

    browser->>server: GET /exampleapp/notes
    activate server
    server-->>browser: HTML document
    deactivate server

    browser->>server: GET /exampleapp/main.css
    activate server
    server-->>browser: CSS file
    deactivate server

    browser->>server: GET /exampleapp/main.js
    activate server
    server-->>browser: JavaScript file
    deactivate server

    Note over browser: JavaScript executes and requests the notes data

    browser->>server: GET /exampleapp/data.json
    activate server
    server-->>browser: Notes as JSON
    deactivate server

    Note over browser: JavaScript renders the notes on the page
```

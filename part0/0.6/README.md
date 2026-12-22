# Exercise 0.6 – New note in Single Page App
```mermaid
sequenceDiagram
    participant browser
    participant server

    Note over browser: User writes a note and clicks Save

    Note over browser: JavaScript event handler executes
    Note over browser: preventDefault() prevents normal form submission

    Note over browser: Creates a note object with content and date
    Note over browser: Adds the note to the notes array
    Note over browser: Renders the updated notes list using DOM

    browser->>server: POST /exampleapp/new_note_spa
    activate server
    Note right of browser: Request body contains JSON note data
    Note right of browser: Content-Type: application/json

    server-->>browser: 201 Created
    deactivate server

    Note over browser: No redirect or page reload occurs
```

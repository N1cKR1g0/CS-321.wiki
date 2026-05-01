# Use Case Diagram
<img alt="image" src="https://github.com/user-attachments/assets/ec86688e-3fef-4169-b33f-0aa661bdc635"/>

* Enter text: allows the user to enter text into the editor
* Format text: text can be formatted with the expected word editor features
* Save text: text can be saved locally and automatically
* View text: text can be viewed while being written
* Paste text: text, formatted or plain, can be pasted into the text editor
* Update graph: A UI element to automatically update the graph upon new changes in text editor
* View graph: graph can be viewed while text is written.
* Edit graph: user can zoom, pan, and move the whole graph
* Export graph: export graph to png image file or json-based text file.

# Consolidated Storyboard 
<img width="580" height="612" alt="CamScanner 4-29-26 21 42(1)n" src="https://github.com/user-attachments/assets/7febf830-701d-4d21-bf54-05ef8acd5abf" />

# MVP Challenges
The primary challenge we faced in deciding which technologies and design to apply towards the MVP was choosing to implement our product either as a web app or as an extension. As both implementations are realistically achievable for our product, the debate centered on which choice is easier and more efficient. The main case for the web app was an easier implementation to go off of as our text editor API creates the basis for a web app, while an extension would allow us greater freedom in writing the code to fit our needs in the event the API’s restrictions limit us. After discussing, we ultimately decided based off of our personal expertise and schedules to go with a web app for its simpler implementation, while leaving the possibility of switching to an extension open in case our product calls for it as the development process continues.

# Technologies Used
The frontend uses **HTML** for the structure of the product, **CSS** to upgrade the layout and interface, and **JavaScript** to handle application logic. The **TinyMCE** API provides the text editor that takes notes from the user so that the headers can be scraped to form the mind map, whose hierarchy and visualization is handled using **D3**. **Firebase** is used for the database backend. We use a layered architecture pattern with UI, application, and persistence layers that each handle unique aspects of the product's implementation. Beyond layered and concern separation patterns, we also used a module pattern, service layer pattern, and debouncing pattern for auto-save.

# Software Reusability
- Text editor: using the **TinyMCE** API as a framework that serves as the text editor for MindScribe 321. The main founders and authors of TinyMCE include _Johan Sorlin_, _Joakim Lindkvist_, and _Andrew Roberts_. This software reuse was beneficial as it conveniently provided us with a reliable text editing tool that allows MindScribe 321 to organize notes into mind maps.
- Graph extraction: using **D3** library to create dynamic, interactive data visualizations in our application. Developed by [d3js.org](https://d3js.org/), this open-source library helps us to extract and construct tree hierarchy from text input with minimal effort. It also supports some of the user actions regarding the graph, such as zooming, dragging, and panning.

# Code Contributions
* Hani - UI.js (initEditor(), onContentChange(), saveDocument(), extractTitle(), setSaveStatus(), loadSharedDocument())
* Nick - HTML regarding to tinymce, mindmapService.js buildHierarchy(), BuildMindmapFromContent() and countNodes().
* Rafael - UI.js (openExportModal(), closeExportModal(), exportAsPNG(), exportAsJSON(), bindEvents()), style.css (body, layout, title, mindmap panel)
* Albert - firebaseService.js: init(), assertReady(), saveDocument(), loadDocument(), listRecentDocuments(). Additionally some of mindMapService as well as some CSS visual changes. Set up Firestore and API key for self-hosting.
* Hoang - UI.js (init, renderMindmap, resetMindMap, enablePanZoom, renderTree, renderTreeSection, drawTreeLinks, drawNodes, writeTexts, drawTextContainer) and additional visual improvement in type.css file.

# Design Diagrams

- Conceptual design diagram for the node js business layer

<img width="691" height="691" alt="concept" src="https://github.com/user-attachments/assets/fdf82439-9091-4369-838e-d0b7c750ea82" />

- Class diagram for (contributed part) mindmapService

<img width="1091" height="532" alt="spec" src="https://github.com/user-attachments/assets/ee8afb1d-2460-4a00-b6b8-a8b291ac355e" />

- Sequence diagram for inter layer interaction

<img width="431" height="542" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/1844e55d-7dec-4bcf-943a-049f47dca641" />

- Conceptual diagram for layer interaction

<img width="941" height="941" alt="structure" src="https://github.com/user-attachments/assets/c2520b0e-449c-46b2-b777-be33ba252062" />

- Conceptual class diagram for the FirebaseService persistence layer

<img width="1410" height="752" alt="image" src="https://github.com/user-attachments/assets/68cacf60-3bb9-4fb6-8dbe-b9ef54bb3ece" />

- Detailed class diagram for the FirebaseService persistence layer

<img width="1152" height="919" alt="image" src="https://github.com/user-attachments/assets/0571902c-1643-48fe-9f32-004659ed1528" />

- Sequence diagram for the saveDocument() function in the FirebaseService persistence layer

<img width="1390" height="768" alt="image" src="https://github.com/user-attachments/assets/eb53d067-9790-4e69-9137-5a4783ab7563" />

- Sequence diagram for the loadDocument() function in the FirebaseService persistence layer

<img width="1358" height="768" alt="image" src="https://github.com/user-attachments/assets/455d8ec8-d550-4ce5-829d-9b7fa711fa67" />

- Sequence diagram for exportAsJSON() in ui.js 

<img width="851" height="546" alt="Screenshot 2026-04-30 at 2 56 27 AM" src="https://github.com/user-attachments/assets/b5d92332-12ed-4dc4-a6d2-b1524aa88304" />

- Sequence diagram for exportAsPNG() in ui.js

<img width="851" height="546" alt="Screenshot 2026-04-30 at 3 33 42 AM" src="https://github.com/user-attachments/assets/8b375450-f934-40e3-a0d3-900a906ee6e9" />

- Conceptual layer interaction diagram for Hani's code contributions

<img width="680" height="760" alt="ui_concepts" src="https://github.com/user-attachments/assets/293374a7-732d-468c-a257-7e5034cff369" />

- Detailed diagram for Hani's code contributions

<img width="770" height="1007" alt="ui_detailed" src="https://github.com/user-attachments/assets/d1ca1134-fc4f-46cd-b61f-4eb28f1ad889" />

- Sequence diagram for onContentChange() in ui.js

<img width="1932" height="1064" alt="ui_content" src="https://github.com/user-attachments/assets/a34b8ef8-8a4f-45f0-9c0b-311432378479" />

- Sequence diagram for loadSharedDocument() in ui.js

<img width="1826" height="1018" alt="ui_loadshared" src="https://github.com/user-attachments/assets/4e93b32a-a765-45c2-9d52-bb39e1b7631c" />

- Concept diagram for exporting

<img width="851" height="546" alt="Screenshot 2026-04-30 at 1 37 02 PM" src="https://github.com/user-attachments/assets/e2a13207-4b12-4205-8228-efd0973afba4" />

- UI class diagram

<img width="851" height="546" alt="Screenshot 2026-04-30 at 1 48 10 PM" src="https://github.com/user-attachments/assets/a557132c-1c30-4ee4-8ff8-433ed43cb529" />

- Mind Map Renderer (Graph construction and visualization)
   * Member: Hoang Anh Quoc Le.
   * Conceptual class diagram:
    <img src="https://github.com/user-attachments/assets/2e2b4b64-2314-4391-9633-3335c750ea5f" />

   * Detailed class diagram:
    <img src="https://github.com/user-attachments/assets/241b3c55-c87d-4969-a5dc-1a65d0cefa78" />

   * Sequence diagrams:   
    <img src="https://github.com/user-attachments/assets/debbf01c-8b54-4336-b2fc-2cfd162a34af" />
    <img src="https://github.com/user-attachments/assets/ac9511dc-7931-4c09-bdef-31d6fe451eab" />
    
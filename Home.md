 # CS-321 wiki
### UML diagram
<img width="842" height="1212" alt="Untitled_Diagram drawio" src="https://github.com/user-attachments/assets/cf799b6c-0dee-4aed-94cf-28cbd6149d7d" />
<img width="592" height="650" alt="image" src="https://github.com/user-attachments/assets/492d9c71-dea3-43ad-8fcd-91d1cfba5935" />


### Use cases

* Enter text: allows the user to enter text into the editor
* Format text: text can be formatted with the expected word editor features
* Save text: text can be saved locally
* View text: text can be viewed while being written
* Import text: text can be imported from a word document or text file.
* Paste text: text can be pasted into the word feild
* Export text: text can be exported into docx, txt, html or md.
* Update graph: there is a UI element to manually update the graph
* View graph: graph can be viewed while text is written.
* Edit graph: user can change the node color, shape and text
* Import graph: import a graph from a csv or json file.
* Export graph: export graph to csv or json.  
### Consolidated Storyboard 
<img width="580" height="612" alt="CamScanner 4-29-26 21 42(1)n" src="https://github.com/user-attachments/assets/7febf830-701d-4d21-bf54-05ef8acd5abf" />


### MVP Challenges
The primary challenge we faced in deciding which technologies and design to apply towards the MVP was choosing to implement our product either as a web app or as an extension. As both implementations are realistically achievable for our product, the debate centered on which choice is easier and more efficient. The main case for the web app was an easier implementation to go off of as our text editor API creates the basis for a web app, while an extension would allow us greater freedom in writing the code to fit our needs in the event the API’s restrictions limit us. After discussing, we ultimately decided based off of our personal expertise and schedules to go with a web app for its simpler implementation, while leaving the possibility of switching to an extension open in case our product calls for it as the development process continues.

### Technologies Used
The frontend uses HTML for the structure of the product, CSS to upgrade the layout and interface, and JavaScript to handle application logic. The TinyMCE API provides the text editor that takes notes from the user so that the headers can be scraped to form the mind map, whose hierarchy and visualization is handled using D3. Firebase is used for the database backend. We use a layered architecture pattern with UI, application, and persistence layers that each handle unique aspects of the product's implementation

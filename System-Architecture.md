# System Architecture 🏗️  

## General Architecture  
The system architecture follows the Model-View-Controller (MVC) pattern, separating concerns between data management, business logic and user interface. The data flow begins when a user uploads a dataset in the allowed format. The application processes this data and stores it in an Apache Jena Fuseki triple store. After this, user can execute queries to extract insights about data, which are visualized using various front-end tools. 

## **Component Overview**  
🟢 **Backend** (Spring Boot)  
- Handles dataset ingestion and RDF storage  
- Processes SPARQL queries and statistical computations  

🔵 **Frontend** (Thymeleaf, HTMX, Bootstrap)  
- Provides interactive data visualization  
- Supports user interactions and dataset management  

🟠 **Data Storage** (Apache Jena Fuseki)  
- Stores RDF triples  
- Enables SPARQL query execution  

🟣 **External Knowledge Sources**  
- DBpedia & Wikidata for schema matching  

## **System Diagram**  
![System Architecture](https://github.com/RadulescuRichardAndrei/Watr/blob/main/report/images/MVCDiagram.png)  

---
**Tags:** #project #infoiasi #wade #web  

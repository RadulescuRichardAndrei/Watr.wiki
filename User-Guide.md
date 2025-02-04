# User Guide 📖  

This guide provides step-by-step instructions for using the **WATR - Web Data Commons Analyzer**.  
Users can upload, download and delete datasets, visualize structured metadata, compare RDF schemas, and generate statistical insights.  

For the complete user guide, refer to:  
📖 [Full User Guide](https://github.com/RadulescuRichardAndrei/Watr/blob/main/report/user-guide.html)  

---

## **1. Main Page 🏠**  
When opening the application, the **main page** presents the sidebar menu with quick access to all functionalities.  
![Main Page](https://github.com/RadulescuRichardAndrei/Watr/blob/main/report/images/mainPage.PNG)  

---

## **2. Uploading a Dataset 📤**  
1️⃣ Navigate to the **Upload Dataset** section.  
2️⃣ Select a dataset file in one of the supported formats (.ttl, .rdf, .nt, .nq, .jsonld, .trig, .owl, .trdf, .rt, .rpb, .pbrdf, .rj, .trix).  
3️⃣ Click the "Upload" button.  
4️⃣ A confirmation message will be displayed if the upload is successful.  
![Upload Dataset](https://github.com/RadulescuRichardAndrei/Watr/blob/main/report/images/uploadDataset.PNG)  

---

## **3. Downloading & Deleting Datasets 💾❌**  
- To **download** a dataset, select it from the list and the download process will start.  
- To **delete** a dataset, click the **"X" button** from the dedicated section and confirm deletion.  
![Download Dataset](https://github.com/RadulescuRichardAndrei/Watr/blob/main/report/images/saveDataset.PNG)  

---

## **4. Visualizing Data**  
### **4.1 Table-Based Visualization 📊**  
1️⃣ Select a dataset.  
2️⃣ The dataset is displayed in a **paginated table** with RDFa metadata.  
![Table View](https://github.com/RadulescuRichardAndrei/Watr/blob/main/report/images/tableView.PNG)  

### **4.2 Graph-Based Visualization 🕸️**  
1️⃣ Select a dataset.  
2️⃣ Filter by subject, predicate, and object. <br>
3️⃣ Click "Generate Graph" button.  
4️⃣ The RDF triples are displayed as an **interactive graph**. <br>
5️⃣ Clicking a node shows detailed information (DBpedia & Wikidata links, statistics, relationships).  
6️⃣ The graph can be exported as **JSON-LD or PNG**.  
![Graph View](https://github.com/RadulescuRichardAndrei/Watr/blob/main/report/images/graphView.PNG)  

---

## **5. Schema Comparison 🔎**  
1️⃣ Select **two datasets** for comparison.  
2️⃣ Click "Find Matches".  
3️⃣ The system finds matching subjects, predicates, and objects.  
4️⃣ Matches based on **DBpedia and Wikidata** are also displayed.  
![Schema Comparison](https://github.com/RadulescuRichardAndrei/Watr/blob/main/report/images/compareSchemas.PNG)  

---

## **6. Generating Statistics 📈**  
1️⃣ Select a dataset.  
2️⃣ Select a triple type or predicate.  
3️⃣ The system generates:  
   - **Top 10 most frequent subjects, predicates, and objects**.  
   - **Predicate-object distribution** (Bar chart for numeric values, Pie chart for non-numeric values).  
![Predicate Statistics](https://github.com/RadulescuRichardAndrei/Watr/blob/main/report/images/pieChart.PNG)  

---

## **7. Video Demonstration 🎥**  
For a detailed walkthrough, watch the video demonstration:  
📽️ [Video Demo](https://drive.google.com/file/d/1eN2lzO6Sl8KjU-r-DgXOnWFJ3nEvkDid/view)  

---

## **8. Additional Help & Documentation 📚**  
For detailed documentation, visit:  
📄 [Technical Report](https://github.com/RadulescuRichardAndrei/Watr/blob/main/report/report.html)  

---
**Tags:** #project #infoiasi #wade #web  

CampusFix

<!DOCTYPE html>
<html>
    <head>
        <title>CampusFix</title>
        <style>
            body {
                font-family: Arial, sans-serif ;
                background: #F5F0FF; 
                margin: 0;
                padding: 20px;  
            }
            
            header{
                background: #6C3BAA;
                color: white;
                text-align: center;
                padding: 20px;
                border-radius: 12px;   
            }
            
            .container{
                background: white;
                padding: 20px;
                margin-top: 20px;
                border-radius: 12px;       
            }
            
            h2 {
                color: #45216D;
            }
            
            input, select, textarea {
                width: 100%;
                padding: 12px;
                margin: 10px 0;
                box-sizing: border-box;
                border: 1px solid #D8B4FE;
                border-radius: 6px;
            }
            
            button {
                background: #6C3BAA;
                color: white;
                padding: 12px;
                border: none;
                border-radius: 6px;
                width: 100%
            }
            
            button:hover {
                background: #45216D;
            }
            
            .complaint {
                background: #F1E8FF;
                padding: 12px;
                margin-top: 12px;
                border-radius:  8px;
            }
            
            .status {
                font-weight: bold;
                color: #8E44AD;
            }
            
            .resolve {
                background: #16845B;
            }
        </style>
    </head>

<body>
    
    <header>
        <h1>🌷CampusFix🌷</h1>
        <p>Report.Track.Resolve.</p>
        <p>College Problem Reporting System</p>
    </header>
    
    <div class= "container">
        <h2>Submit a Complaint</h2>
        <form id="complaintForm">
            
            <input type="text"" id="name"
            placeholder="Enter Student Name"
     required>
     
             <select id="category" required>
                 <option value="">Select Category</option>
                 <option>classroom</option>
                 <option>library</option>
                 <option>washroom</option>
                 <option>electricity</option>
                 <option>other</option>
             </select>
             
             <textarea id="description"
             placeholder="Describe your problem"
             required></textarea>
             
             <button type="submit">
                 Submit Complaint
             </button>
             
        </form>
        
    </div>
    <div class="container">
        <h2>Complaint Records</h2>
        <div id="complaintlist">
            No complaints submitted yet. 
        </div>
        
    </div>
    <script>
        
        let complaints= JSON.parse(
            localStorage. getItem("complaints")
        )||[];
        
        const form =
        document. getElementById("complaintForm");
        
        const list =
        document. getElementById("complaintlist");
        
        function displayComplaints() {
            
            list. innerHTML = "";
            
            if(complaints.length === 0) {
                list. textContent = " No complaints yet.";
                
                return;
            }
            
            complaints. forEach(function (item, index)
            {
                let div =
          document. createElement("div");
                div. className = "complaint";
                
                let heading =
          document. createElement("h3");
                heading. textContent = item. category;
                let id = document. createElement("p");
                id. textContent = "Complaint ID:" + (item.id || "Old record");
                
                let date = document. createElement("p");
                date. textContent = "Date:"+(item.date || "Not available");
                
                let student =
          document. createElement("p");
                student. textContent = "Student: " + item. name;
                
                let description =
           document. createElement("p");
                description. textContent = item. description;
                
                let status = document.createElement("p");
                status. className= "status";
                status. textContent= "status:" + item. status;
                div. append(id, heading, date, student, description, status);
                
                if (item.status === "pending") {
                    
                    let button =
             document. createElement("button");
                    button. className = "resolve";
                    button. textContent = " Mark as Resolved";
                    button. onclick = function() {
                        complaints[index].status = "Resolved";
                        localStorage. setItem(
                            "complaints", 
                            
JSON. stringify(complaints)
                        );
                        displayComplaints();
                    };
                    div. appendChild(button);
                }
                
                list. appendChild(div);
            });
        }
        form. addEventListener("submit", function(event) {
            
            event. preventDefault();
            
            let complaint = {
             id: "CF" + String(complaints.length + 1).padStart(3, "0"), 
             
             date: new
          Date( ). toLocaleDateString( ), 
                
                name:
            document.getElementById("name"). value, 
                category:
            document. getElementById("category"). value, 
                description:
           document.getElementById("description"). value, 
                status: "pending"
            };
            
            complaints. push(complaint);
            
            localStorage. setItem(
                "complaints", 
                JSON. stringify(complaints)
            );
            form. reset();
            
            displayComplaints();
        });
        displayComplaints();
    </script>
</body>
</html>

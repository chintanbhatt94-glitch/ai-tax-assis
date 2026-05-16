# AI Tax Assistant — Complete Online Cloud Project

This project is ready for:

- Railway deployment
- Vercel deployment
- OpenAI integration
- Excel upload automation
- AI tax advisor
- Capital gain calculator

No local installation required.

---

# STEP 1 — CREATE GITHUB REPOSITORY

Create repository:

```text
ai-tax-assistant
```

---

# STEP 2 — FILE STRUCTURE

```text
ai-tax-assistant/
│
├── backend/
│   ├── package.json
│   ├── server.js
│   ├── .env
│   └── uploads/
│
└── frontend/
    ├── index.html
    └── style.css
```

---

# BACKEND

---

# backend/package.json

```json
{
  "name": "ai-tax-assistant",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "multer": "^1.4.5-lts.1",
    "openai": "^4.56.0",
    "xlsx": "^0.18.5"
  }
}
```

---

# backend/server.js

```javascript
const express = require("express");
const cors = require("cors");
const multer = require("multer");
const XLSX = require("xlsx");
const OpenAI = require("openai");
require("dotenv").config();

const app = express();

app.use(cors());
app.use(express.json());

const upload = multer({
    dest: "uploads/"
});

const openai = new OpenAI({
    apiKey: process.env.OPENAI_API_KEY
});

app.get("/",(req,res)=>{

    res.send("AI Tax Assistant Running");

});

app.post("/calculate",(req,res)=>{

    const {
        purchasePrice,
        salePrice,
        assetType,
        holdingMonths
    } = req.body;

    const gain =
        salePrice - purchasePrice;

    let rate = 0;

    if(assetType === "equity"){

        rate =
            holdingMonths >= 12
            ? 0.125
            : 0.20;

    }

    else if(assetType === "property"){

        rate =
            holdingMonths >= 24
            ? 0.20
            : 0.30;

    }

    else if(assetType === "crypto"){

        rate = 0.30;

    }

    const tax = gain * rate;

    res.json({

        gain,
        tax,
        gainType:
            holdingMonths >= 12
            ? "LTCG"
            : "STCG"

    });

});

app.get("/ask-ai",async(req,res)=>{

    try{

        const question = req.query.question;

        const response =
            await openai.chat.completions.create({

                model:"gpt-4.1-mini",

                messages:[
                    {
                        role:"system",
                        content:
                        "You are an expert Indian Chartered Accountant and tax advisor."
                    },
                    {
                        role:"user",
                        content:question
                    }
                ]

            });

        res.json({
            answer:
            response.choices[0].message.content
        });

    }

    catch(error){

        res.status(500).json({
            error:error.message
        });

    }

});

app.post(
    "/upload",
    upload.single("file"),
    async(req,res)=>{

        const workbook =
            XLSX.readFile(req.file.path);

        const sheet =
            workbook.Sheets[
                workbook.SheetNames[0]
            ];

        const rows =
            XLSX.utils.sheet_to_json(sheet);

        let totalGain = 0;

        rows.forEach(r=>{

            totalGain +=
                Number(r["Sale Price"] || 0)
                -
                Number(r["Purchase Price"] || 0);

        });

        res.json({
            totalGain,
            rows
        });

});

const PORT =
    process.env.PORT || 3000;

app.listen(PORT,()=>{

    console.log("Server running on port " + PORT);

});
```

---

# backend/.env

```text
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
```

---

# FRONTEND

---

# frontend/index.html

```html
<!DOCTYPE html>
<html>
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>AI Tax Assistant</title>

<link rel="stylesheet" href="style.css">

</head>
<body>

<div class="container">

    <h1>AI Tax Assistant</h1>

    <div class="card">

        <h2>Capital Gain Calculator</h2>

        <select id="assetType">
            <option value="equity">Equity</option>
            <option value="property">Property</option>
            <option value="crypto">Crypto</option>
        </select>

        <input type="number" id="purchasePrice" placeholder="Purchase Price">

        <input type="number" id="salePrice" placeholder="Sale Price">

        <input type="number" id="holdingMonths" placeholder="Holding Months">

        <button onclick="calculateTax()">
            Calculate Tax
        </button>

        <div id="result"></div>

    </div>

    <div class="card">

        <h2>Upload Excel</h2>

        <input type="file" id="excelFile">

        <button onclick="uploadExcel()">
            Upload Excel
        </button>

        <div id="excelResult"></div>

    </div>

    <div class="card">

        <h2>AI Tax Advisor</h2>

        <input type="text" id="question" placeholder="Ask AI anything">

        <button onclick="askAI()">
            Ask AI
        </button>

        <div id="chat"></div>

    </div>

</div>

<script>

const API = "https://YOUR-RAILWAY-URL.up.railway.app";

async function calculateTax(){

    const response = await fetch(
        `${API}/calculate`,
        {
            method:"POST",
            headers:{
                "Content-Type":"application/json"
            },
            body:JSON.stringify({
                assetType:
                    document.getElementById("assetType").value,

                purchasePrice:
                    Number(document.getElementById("purchasePrice").value),

                salePrice:
                    Number(document.getElementById("salePrice").value),

                holdingMonths:
                    Number(document.getElementById("holdingMonths").value)
            })
        }
    );

    const data = await response.json();

    document.getElementById("result").innerHTML = `

        <h3>Capital Gain: ₹${data.gain}</h3>

        <h3>Total Tax: ₹${data.tax}</h3>

        <h3>${data.gainType}</h3>

    `;

}

async function askAI(){

    const question =
        document.getElementById("question").value;

    const response = await fetch(
        `${API}/ask-ai?question=${question}`
    );

    const data = await response.json();

    document.getElementById("chat").innerHTML += `

        <div class="chat">
            ${data.answer}
        </div>

    `;

}

async function uploadExcel(){

    const fileInput =
        document.getElementById("excelFile");

    const formData = new FormData();

    formData.append(
        "file",
        fileInput.files[0]
    );

    const response = await fetch(
        `${API}/upload`,
        {
            method:"POST",
            body:formData
        }
    );

    const data = await response.json();

    document.getElementById("excelResult").innerHTML = `

        <h3>Total Gain: ₹${data.totalGain}</h3>

    `;

}

</script>

</body>
</html>
```

---

# frontend/style.css

```css
body{
    font-family:Arial;
    background:#0b1220;
    color:white;
    padding:30px;
}

.container{
    max-width:1200px;
    margin:auto;
}

.card{
    background:#111827;
    padding:30px;
    border-radius:20px;
    margin-bottom:25px;
}

input,
select,
button{
    width:100%;
    padding:14px;
    margin-top:12px;
    border-radius:12px;
    border:none;
}

button{
    background:#2563eb;
    color:white;
    font-weight:bold;
    cursor:pointer;
}

.chat{
    background:#1f2937;
    padding:15px;
    border-radius:12px;
    margin-top:15px;
}
```

---

# RAILWAY DEPLOYMENT

Go to:

- urlRailwayhttps://railway.app

Steps:

1. Login with GitHub
2. New Project
3. Deploy from GitHub Repo
4. Select repo
5. Add Environment Variable:

```text
OPENAI_API_KEY
```

6. Deploy

Railway gives backend URL.

---

# VERCEL DEPLOYMENT

Go to:

- urlVercelhttps://vercel.com

Steps:

1. Import GitHub repo
2. Select frontend folder
3. Deploy

---

# FINAL RESULT

You get:

✅ Live AI Tax Website

✅ AI Chatbot

✅ Excel Upload Automation

✅ Cloud Deployment

✅ Public URL

✅ AI Tax Recommendations

✅ Tax Calculator

---

# NEXT FEATURES

You can further add:

- ITR JSON generation
- GST module
- AIS reconciliation
- 26AS parser
- scrutiny prediction
- WhatsApp integration
- CA dashboard
- client login
- payment gateway
- subscription SaaS

---

# Official Websites

- urlRailwayhttps://railway.app
- urlVercelhttps://vercel.com
- urlOpenAI Platformhttps://platform.openai.com
- urlGitHubhttps://github.com


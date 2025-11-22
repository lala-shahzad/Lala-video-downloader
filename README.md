<!DOCTYPE html>
<html lang="ur">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سوشل میڈیا ویڈیو ڈاؤنلوڈر - ایک کلک میں ڈاؤن لوڈ کریں</title>
    <style>
        /* CSS Styling */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            text-align: right; /* Align text to right for Urdu */
            direction: rtl; /* Right-to-left direction for Urdu */
        }

        .container {
            background-color: #ffffff;
            padding: 40px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            max-width: 600px;
            width: 90%;
        }

        h1 {
            color: #2c3e50;
            margin-bottom: 10px;
            font-size: 2em;
        }

        p.subtitle {
            color: #7f8c8d;
            margin-bottom: 30px;
            font-size: 1.1em;
        }

        .input-group {
            display: flex;
            margin-bottom: 20px;
        }

        input[type="url"] {
            flex-grow: 1;
            padding: 15px 20px;
            border: 2px solid #bdc3c7;
            border-radius: 8px 0 0 8px; /* Rounded left corner for RTL */
            font-size: 1em;
            outline: none;
            transition: border-color 0.3s;
            text-align: right;
        }
        
        input[type="url"]:focus {
            border-color: #3498db;
        }

        button {
            background-color: #3498db;
            color: white;
            padding: 15px 25px;
            border: none;
            border-radius: 0 8px 8px 0; /* Rounded right corner for RTL */
            cursor: pointer;
            font-size: 1em;
            font-weight: bold;
            transition: background-color 0.3s, transform 0.1s;
        }

        button:hover {
            background-color: #2980b9;
        }

        button:active {
            transform: scale(0.98);
        }

        .result-box {
            background-color: #ecf0f1;
            padding: 20px;
            border-radius: 10px;
            border: 1px dashed #bdc3c7;
            text-align: center;
            display: none; /* Hide by default */
        }
        
        .result-box p {
            color: #34495e;
            font-weight: bold;
        }
        
        .download-button {
            display: inline-block;
            background-color: #27ae60;
            color: white;
            padding: 12px 25px;
            border-radius: 8px;
            text-decoration: none;
            margin-top: 15px;
            transition: background-color 0.3s;
        }
        
        .download-button:hover {
            background-color: #2ecc71;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>🚀 تمام سوشل میڈیا ویڈیوز ڈاؤنلوڈر</h1>
        <p class="subtitle">Instagram، Facebook، TikTok، اور دیگر پلیٹ فارمز سے ویڈیوز آسانی سے ڈاؤن لوڈ کریں!</p>

        <div class="input-group">
            <input type="url" id="videoLink" placeholder="یہاں ویڈیو کا لنک پیسٹ کریں..." required>
            <button onclick="downloadVideo()">ڈاؤن لوڈ کریں</button>
        </div>

        <div id="resultBox" class="result-box">
            <p>لنک کا تجزیہ کیا جا رہا ہے...</p>
            <a href="#" class="download-button" style="display: none;" id="finalDownloadLink">ویڈیو ڈاؤن لوڈ (HD)</a>
        </div>
        
    </div>

    <script>
        // JavaScript for basic functionality (Dummy/Frontend only)
        function downloadVideo() {
            const linkInput = document.getElementById('videoLink');
            const resultBox = document.getElementById('resultBox');
            const finalDownloadLink = document.getElementById('finalDownloadLink');
            const videoLink = linkInput.value.trim();

            if (videoLink === "") {
                alert("براہ کرم ویڈیو کا لنک داخل کریں۔");
                return;
            }

            // Show loading/result box
            resultBox.style.display = 'block';
            resultBox.querySelector('p').innerText = 'آپ کا لنک موصول ہو گیا ہے۔ برائے مہربانی انتظار کریں...';
            finalDownloadLink.style.display = 'none'; // Hide button initially

            // --- Real-world scenario would involve an API call here ---
            // Simulating a delay and success for frontend effect
            setTimeout(() => {
                // Check if the link is vaguely valid (just for demo)
                if (videoLink.startsWith("http")) {
                    resultBox.querySelector('p').innerHTML = '✅ ویڈیو ڈاؤن لوڈ کے لیے تیار ہے! کوالٹی منتخب کریں۔';
                    
                    // The href would be set to the actual video file URL by the backend
                    finalDownloadLink.href = "#"; // Replace '#' with actual video link
                    finalDownloadLink.style.display = 'inline-block';
                } else {
                    resultBox.querySelector('p').innerHTML = '❌ غلط لنک! براہ کرم ایک درست URL داخل کریں۔';
                    finalDownloadLink.style.display = 'none';
                }
            }, 2000); // 2 second delay
        }
    </script>

</body>
</html>

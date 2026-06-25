<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عيد ميلاد سعيد سديم!</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }

        .container {
            text-align: center;
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 400px;
            width: 90%;
        }

        h2 {
            color: #333;
            margin-bottom: 20px;
        }

        input {
            width: 80%;
            padding: 12px 20px;
            font-size: 18px;
            border: 2px solid #ddd;
            border-radius: 25px;
            outline: none;
            text-align: center;
            transition: 0.3s;
        }

        input:focus {
            border-color: #ff4757;
        }

        button {
            margin-top: 15px;
            padding: 10px 30px;
            font-size: 16px;
            background-color: #ff4757;
            color: white;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            transition: 0.3s;
        }

        button:hover {
            background-color: #e84118;
            transform: scale(1.05);
        }

        .message {
            margin-top: 25px;
            font-size: 24px;
            font-weight: bold;
            color: #ff4757;
            line-height: 1.6;
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.5s ease;
        }

        .message.show {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>

<div class="container">
    <h2>كام سنة بقا؟ 😉</h2>
    <input type="number" id="ageInput" placeholder="اكتب السن هنا...">
    <br>
    <button onclick="checkAge()">دوس هنا</button>
    
    <div id="resultMessage" class="message"></div>
</div>

<script>
    function checkAge() {
        const age = document.getElementById('ageInput').value;
        const result = document.getElementById('resultMessage');
        
        if (age == 21) {
            result.innerHTML = "كل سنة وأنتي طيبة يا سديم 🎂<br>عيد ميلاد سعيد... يقرعاااااااااااااااااا 🧑‍🦲🎈";
            result.classList.add('show');
        } else if (age == "") {
            result.innerHTML = "اكتبي السن الأول يا قرعة! 🙄";
            result.classList.add('show');
        } else {
            result.innerHTML = "رقم غلط! مش ده سن سديم القرعة 🤫";
            result.classList.add('show');
        }
    }
</script>

</body>
</html>

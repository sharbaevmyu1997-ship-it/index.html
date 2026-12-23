<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Oddiy Parol Generatori</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #0d1117;
            color: #c9d1d9;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .box {
            background-color: #161b22;
            padding: 30px;
            border-radius: 12px;
            border: 1px solid #30363d;
            text-align: center;
            width: 300px;
        }
        h2 {
            margin-top: 0;
            color: #58a6ff;
        }
        input {
            width: 90%;
            padding: 10px;
            font-size: 16px;
            text-align: center;
            margin: 15px 0;
            border-radius: 6px;
            border: 1px solid #30363d;
            background: #0d1117;
            color: #ffffff;
        }
        button {
            background-color: #238636;
            color: white;
            border: none;
            padding: 10px 20px;
            font-size: 16px;
            border-radius: 6px;
            cursor: pointer;
            width: 100%;
        }
        button:hover {
            background-color: #2ea043;
        }
    </style>
</head>
<body>

<div class="box">
    <h2>Parol Generatori</h2>
    <input type="text" id="password" readonly placeholder="Parol shu yerda chiqadi">
    <button onclick="generatePassword()">Yangi parol yaratish</button>
</div>

<script>
    function generatePassword() {
        const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*";
        let password = "";
        for (let i = 0; i < 12; i++) {
            const randomIndex = Math.floor(Math.random() * chars.length);
            password += chars[randomIndex];
        }
        document.getElementById("password").value = password;
    }
</script>

</body>
</html>

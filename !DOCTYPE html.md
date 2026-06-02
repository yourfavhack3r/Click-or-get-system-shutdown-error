#   
<!DOCTYPE html>  
<html>  
<head>  
    <title>Game Status</title>  
    <style>  
        body {  
            background-color: black;  
            color: white;  
            font-family: Arial, sans-serif;  
            text-align: center;  
            padding-top: 120px;  
        }  
  
        .box {  
            border: 2px solid white;  
            padding: 30px;  
            display: inline-block;  
        }  
  
        h1 {  
            color: red;  
        }  
  
        button {  
            margin-top: 20px;  
            padding: 10px 20px;  
            font-size: 18px;  
        }  
    </style>  
</head>  
<body>  
    <div class="box">  
        <h1>APPLICATION CLOSED</h1>  
        <p>The game has been closed due to a system error.</p>  
        <p>Error Code: CE-PRANK-0001</p>  
        <button onclick="reveal()">Continue</button>  
    </div>  
  
    <script>  
        function reveal() {  
            document.body.innerHTML =  
                '<h1>You got pranked! 😆</h1><p>Nothing was actually closed.</p>';  
        }  
    </script>  
</body>  
</html>  

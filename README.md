<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>I LOVE YOU</title>

<style>
    *{
        margin:0;
        padding:0;
        box-sizing:border-box;
        font-family: Arial, sans-serif;
    }

    body{
        height:100vh;
        overflow:hidden;
        display:flex;
        justify-content:center;
        align-items:center;
        background: linear-gradient(-45deg, #ff4e8a, #ff99cc, #8a2be2, #ff6ec7);
        background-size: 400% 400%;
        animation: bg 10s ease infinite;
    }

    @keyframes bg{
        0%{background-position:0% 50%;}
        50%{background-position:100% 50%;}
        100%{background-position:0% 50%;}
    }

    .container{
        text-align:center;
        color:white;
        z-index:2;
        animation: naikTurun 3s infinite ease-in-out;
    }

    h1{
        font-size:70px;
        text-shadow:0 0 20px white;
    }

    p{
        margin-top:20px;
        font-size:22px;
        max-width:600px;
        line-height:1.6;
        text-shadow:0 0 10px black;
    }

    @keyframes naikTurun{
        0%{
            transform:translateY(0px);
        }
        50%{
            transform:translateY(-15px);
        }
        100%{
            transform:translateY(0px);
        }
    }

    /* Hati jatuh */
    .heart{
        position:absolute;
        color:white;
        font-size:20px;
        animation: jatuh linear infinite;
        opacity:0.8;
    }

    @keyframes jatuh{
        0%{
            transform:translateY(-100px);
            opacity:0;
        }

        100%{
            transform:translateY(110vh);
            opacity:1;
        }
    }
</style>
</head>

<body>

<div class="container">
    <h1>❤️ I LOVE YOU ❤️</h1>

    <p>
        Kamu seperti bintang di langit malam, <br>
        selalu bersinar di setiap langkah hidupku. <br>
        Terima kasih sudah hadir dan membuat hariku lebih indah ✨
    </p>
</div>

<script>

    // Membuat hati jatuh
    for(let i = 0; i < 40; i++){

        let heart = document.createElement("div");
        heart.classList.add("heart");

        heart.innerHTML = "❤";

        heart.style.left = Math.random() * 100 + "vw";
        heart.style.animationDuration = (Math.random() * 5 + 3) + "s";
        heart.style.fontSize = (Math.random() * 20 + 10) + "px";

        document.body.appendChild(heart);
    }

</script>

</body>
</html>

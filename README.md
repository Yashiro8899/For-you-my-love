
<!DOCTYPE html>
<html lang="tl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para sa'yo 💗</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            padding: 35px 15px;
            min-height: 100vh;
            font-family: 'Georgia', serif;

            background: linear-gradient(
                135deg,
                #FFD1DC,
                #FF69B4,
                #DB7093
            );

            background-size: 200% 200%;
            animation: gradientMove 10s ease infinite;

            display: flex;
            justify-content: center;
            align-items: center;
            color: #fff;
        }

        .card {
            width: 100%;
            max-width: 800px;

            background: rgba(255, 255, 255, 0.18);
            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);

            padding: 45px;
            border: 1px solid rgba(255, 255, 255, 0.35);
            border-radius: 20px;

            box-shadow:
                0 20px 40px rgba(219, 112, 147, 0.3),
                0 0 30px rgba(255, 255, 255, 0.15);

            animation: fadeIn 2s ease;
            position: relative;
            cursor: pointer;
        }

        h1 {
            text-align: center;
            font-weight: normal;
            letter-spacing: 2px;
            margin-bottom: 10px;
            color: #fff;
            font-size: 32px;
            text-shadow: 0 2px 10px rgba(199, 21, 133, 0.2);
        }

        .subtitle {
            text-align: center;
            font-size: 12px;
            letter-spacing: 3px;
            margin-bottom: 35px;
            opacity: 0.85;
        }

        p {
            line-height: 1.9;
            font-size: 16px;
            margin-bottom: 23px;
            white-space: pre-line;
            color: #fff;
            text-align: justify;
        }

        .question {
            text-align: center;
            font-size: 23px;
            line-height: 1.7;
            margin: 35px 0;
            font-style: italic;
            text-shadow: 0 2px 10px rgba(199, 21, 133, 0.2);
        }

        .signature {
            text-align: right;
            margin-top: 30px;
            font-style: italic;
            opacity: 0.95;
            font-size: 17px;
        }

        .heart {
            text-align: center;
            font-size: 32px;
            margin-top: 20px;
            color: #FF69B4;
            text-shadow: 0 0 15px rgba(255, 255, 255, 0.8);
            animation: pulse 1.5s infinite;
        }

        .tap {
            text-align: center;
            font-size: 13px;
            opacity: 0.85;
            margin-bottom: 25px;
            color: #fff;
            letter-spacing: 1px;
            animation: pulse 2s infinite;
        }

        .divider {
            width: 65px;
            height: 1px;
            background: rgba(255,255,255,0.7);
            margin: 25px auto 35px;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.15); }
            100% { transform: scale(1); }
        }

        @keyframes gradientMove {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* FLOATING HEARTS */

        .floating-heart {
            position: fixed;
            bottom: -30px;
            pointer-events: none;
            animation: floatUp linear forwards;
            z-index: 0;
            opacity: 0.7;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 0;
            }
            20% {
                opacity: 0.7;
            }
            100% {
                transform: translateY(-110vh) rotate(40deg);
                opacity: 0;
            }
        }

        /* MOBILE RESPONSIVE */

        @media (max-width: 600px) {
            body {
                padding: 20px 12px;
            }

            .card {
                padding: 25px 22px;
            }

            h1 {
                font-size: 27px;
            }

            p {
                font-size: 14px;
                line-height: 1.85;
                text-align: left;
            }

            .question {
                font-size: 20px;
            }
        }

    </style>
</head>

<body>

    <!-- BACKGROUND MUSIC -->
    <audio id="bgm" loop preload="auto">
        <source src="be-with-you-ridleys.mp3" type="audio/mpeg">
    </audio>

    <div class="card" onclick="playMusic()">

        <div class="tap" id="tapText">
            ♡ Tap anywhere to play the song ♡
        </div>

        <h1>Hi, Sebo…</h1>

        <div class="subtitle">
            A LETTER FROM MY HEART
        </div>

        <div class="divider"></div>

        <p>
Alam kong maaaring nakakagulat ito, at humihingi ako ng paumanhin kung ngayon ko lamang nagawang sabihin sa'yo ang lahat ng ito. Matagal ko na itong kinimkim, ngunit dumating na yata ako sa puntong hindi ko na kayang ikulong pa sa katahimikan ang damdaming matagal ko nang pilit itinatago.
        </p>

        <p>
May isang bagay akong hindi naging tapat sa'yo noon. Nagsinungaling ako nang sabihin kong wala akong ibang nararamdaman, sapagkat ang totoo, bago pa man tayo maging magkaibigan, may pagtingin na ako sa'yo. At habang tumatagal, habang mas nakikilala kita at mas marami tayong napagsasaluhan, hindi ko namamalayang lalo akong nahuhulog sa'yo.
        </p>

        <p>
I used to think it was just infatuation, perhaps even limerence. Akala ko'y lilipas din, na baka dala lamang ng paghanga ang lahat. But I was wrong. Because somewhere along the way, I stopped falling for the idea of you and started falling for the person you truly are. I fell for your soul, for the little things that make you who you are, and for the person I continue to discover every time we talk.
        </p>

        <p>
Matagal ko nang gustong sabihin sa'yo ang nararamdaman ko. Maraming beses kong pinag-isipan kung paano, maraming beses ding muntik nang mabitawan ang mga salitang ito. Ngunit sa bawat pagkakataon, nauunahan ako ng kaba at takot. Takot na baka kapag ipinagtapat ko ang lahat, magbago ang tingin mo sa akin. Na baka sa pagsasabi ng katotohanan, mawala ang pagkakaibigang matagal kong ipinagpapasalamat.
        </p>

        <p>
Perhaps to you, all of this was nothing more than an ordinary friendship. Mga simpleng usapan, tawanan, at mga araw na lumilipas. But to me, those little moments meant more than you could ever imagine. You became someone I looked forward to talking to, someone who could make an ordinary day feel a little less ordinary, someone who gave me a reason to stay, and someone who gave colors to my monochromatic world. Every moment without you is a bore.
        </p>

        <p>
At oo, ikaw iyon. Ikaw ang taong tinutukoy ko sa bawat notes, reposts, at mga patama kong tila walang pinatutungkulan. Ikaw ang nasa likod ng mga salitang hindi ko kayang sabihin nang harapan. Sa bawat pagkakataong may gusto akong ipahiwatig, ikaw ang lihim na nais kong makabasa.
        </p>

        <p>
Gusto kong malaman mo na hindi ko ito sinasabi upang obligahin kang suklian ang nararamdaman ko. Hindi mo kailangang pilitin ang sarili mong makaramdam ng katulad ng sa akin. Whatever your answer may be, I will respect it. Ayokong maging dahilan ang pagtatapat kong ito upang maramdaman mong kailangan mong suklian ang isang bagay na hindi mo naman hinihingi.
        </p>

        <p>
But if there is one thing I am certain of, it is that I want to be there for you. I want to take care of you, to make you feel loved in ways both big and small, to celebrate every little victory of yours, and to be your number one fan even on the days when you find it difficult to believe in yourself. I want to know your dreams, listen to your stories, and be someone you can count on. Not because I expect something in return, but because that is how much I want to care for you.
        </p>

        <p>
And there's one more thing I want you to know. I want to learn you, slowly and patiently. Gusto kong aralin ang bawat bahagi ng pagkatao mo, pati ang mga bagay na maaaring hindi madaling maintindihan ng iba. I want to learn your language, not just the words you speak, but the way you express yourself, the things that make you happy, the things that hurt you, and even the silence you sometimes find yourself in.
        </p>

        <p>
Gusto kong maging fluent sa lengguwahe mo, hanggang sa dumating ang araw na hindi mo na kailangang paulit-ulit na ipaliwanag ang sarili mo para lamang maintindihan kita. I know it will take time, and I'm willing to take every step, one word and one lesson at a time. Because I don't just want to know you; I want to understand you.
        </p>

        <p>
Hindi ito dahil sa kalasingan, bugso ng damdamin, o isang gabing bigla na lamang akong nagkaroon ng lakas ng loob. Hindi ito panandaliang paghanga. Matagal na kitang gusto, at mas pinili ko lamang manahimik dahil mas pinahahalagahan ko ang presensya mo kaysa sa lakas ng loob kong umamin.
        </p>

        <p>
But I think it is finally time to let my heart speak, even if my voice trembles.
        </p>

        <p>
Kaya ngayon, sa kabila ng lahat ng kaba at pangamba, may isa lamang akong hiling na nais kong itanong sa'yo:
        </p>

        <div class="question">
            Kung papayagan mo,<br>
            maaari ba kitang ligawan? ♡
        </div>

        <p>
Hindi ko hinihiling na mahalin mo rin ako ngayon. Hinihiling ko lamang ang pagkakataong mapatunayan sa'yo na ang damdaming ito ay hindi basta mga salitang matagal kong inipon, kundi isang intensiyong handa kong panindigan.
        </p>

        <p>
Because after all this time, I no longer want to love you only through unsent messages, hidden notes, and words left unspoken.
        </p>

        <p>
This time, I want you to know. And if you'll let me, I want to make you feel it, too.
        </p>

        <div class="heart">💗</div>

        <div class="signature">
            — mula sa akin, nang buong puso
        </div>

    </div>

    <script>

        let hasPlayed = false;

        function playMusic() {

            if (hasPlayed) return;

            const music = document.getElementById("bgm");
            const tapText = document.getElementById("tapText");

            music.muted = false;

            music.play().then(() => {
                tapText.style.display = "none";
                hasPlayed = true;
            }).catch(() => {
                console.log("Music playback failed. Tap again.");
            });

        }

        // FLOATING HEART ANIMATION

        const hearts = ["♡", "♥", "💗", "💕"];

        function createHeart() {
            const heart = document.createElement("div");

            heart.className = "floating-heart";
            heart.innerHTML = hearts[
                Math.floor(Math.random() * hearts.length)
            ];

            heart.style.left = Math.random() * 100 + "vw";
            heart.style.fontSize = (14 + Math.random() * 18) + "px";
            heart.style.animationDuration = (7 + Math.random() * 6) + "s";

            document.body.appendChild(heart);

            setTimeout(() => {
                heart.remove();
            }, 14000);
        }

        setInterval(createHeart, 800);

    </script>

</body>
</html>

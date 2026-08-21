<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Happy 19th Birthday Ziya 💗</title>

<style>

/* =====================================================
   BASIC SETTINGS
===================================================== */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {

    font-family: "Segoe UI", Arial, sans-serif;

    color: #6d3450;

    background:
        radial-gradient(circle at 10% 10%, #ffffff 0 2px, transparent 3px),
        radial-gradient(circle at 80% 20%, #ffffff 0 2px, transparent 3px),
        linear-gradient(
            135deg,
            #fff1f7,
            #ffdce9,
            #f9e6ff
        );

    min-height: 100vh;

    overflow-x: hidden;
}


/* =====================================================
   SPARKLE BACKGROUND
===================================================== */

body::before {

    content: "";

    position: fixed;

    inset: 0;

    pointer-events: none;

    opacity: 0.4;

    background-image:
        radial-gradient(#ffffff 1px, transparent 1px);

    background-size: 30px 30px;

    animation: sparkleMove 10s linear infinite;

    z-index: 0;
}

@keyframes sparkleMove {

    from {
        background-position: 0 0;
    }

    to {
        background-position: 60px 60px;
    }
}


/* =====================================================
   FLOATING HEARTS
===================================================== */

.floating-heart {

    position: fixed;

    bottom: -50px;

    font-size: 25px;

    pointer-events: none;

    z-index: 1;

    animation: floatingHeart linear infinite;

}

@keyframes floatingHeart {

    0% {

        transform:
            translateY(0)
            rotate(0deg)
            scale(0.8);

        opacity: 0;

    }

    15% {

        opacity: 0.8;

    }

    100% {

        transform:
            translateY(-115vh)
            rotate(360deg)
            scale(1.3);

        opacity: 0;

    }

}


/* =====================================================
   MAIN CONTAINER
===================================================== */

.container {

    width: 92%;

    max-width: 1150px;

    margin: auto;

    position: relative;

    z-index: 2;

}


/* =====================================================
   HERO
===================================================== */

.hero {

    text-align: center;

    padding:

        55px
        10px
        25px;

}

.hero-small {

    font-size: 13px;

    letter-spacing: 3px;

    color: #a65a79;

    margin-bottom: 12px;

}

.hero h1 {

    font-family: Georgia, serif;

    font-size:
        clamp(
            4rem,
            12vw,
            8rem
        );

    color: #df4f87;

    text-shadow:

        0 5px 0 #ffd0e0,
        0 10px 25px #d85b8725;

    animation: heartbeat 2s infinite;

}

@keyframes heartbeat {

    0%,
    100% {

        transform: scale(1);

    }

    50% {

        transform: scale(1.035);

    }

}

.hero h2 {

    font-family: Georgia, serif;

    font-weight: normal;

    font-size:
        clamp(
            1.2rem,
            4vw,
            2rem
        );

    color: #793c59;

}

.hero-decoration {

    margin-top: 18px;

    font-size: 28px;

    letter-spacing: 8px;

}


/* =====================================================
   GENERAL CARD
===================================================== */

.card {

    background:

        rgba(
            255,
            255,
            255,
            0.78
        );

    backdrop-filter: blur(14px);

    border:

        1px solid
        rgba(
            255,
            255,
            255,
            0.9
        );

    border-radius: 30px;

    box-shadow:

        0 20px 55px
        rgba(
            150,
            60,
            100,
            0.14
        );

    padding: 30px;

    margin: 25px 0;

}


/* =====================================================
   PHOTO + LETTER LAYOUT
===================================================== */

.main-section {

    display: grid;

    grid-template-columns:
        minmax(300px, 0.85fr)
        minmax(350px, 1.15fr);

    gap: 28px;

    align-items: start;

}


/* =====================================================
   PHOTO SIDE
===================================================== */

.photo-side {

    position: sticky;

    top: 20px;

    text-align: center;

}

.photo-wrapper {

    position: relative;

    padding: 9px;

    border-radius: 30px;

    background:

        linear-gradient(
            135deg,
            #ffb7d1,
            #ffffff,
            #f5c9ff,
            #ffb7d1
        );

    box-shadow:

        0 20px 50px
        rgba(
            194,
            75,
            125,
            0.25
        );

    animation: photoFloat 5s ease-in-out infinite;

}

@keyframes photoFloat {

    0%,
    100% {

        transform:
            translateY(0);

    }

    50% {

        transform:
            translateY(-7px);

    }

}

.photo-wrapper img {

    display: block;

    width: 100%;

    border-radius: 23px;

}


/* Cute heart attached to photo */

.photo-heart {

    position: absolute;

    right: -13px;

    top: -16px;

    width: 58px;

    height: 58px;

    display: flex;

    align-items: center;

    justify-content: center;

    border-radius: 50%;

    background: #ffffff;

    font-size: 32px;

    box-shadow:

        0 8px 20px
        rgba(
            180,
            60,
            100,
            0.2
        );

    animation: heartbeat 1.5s infinite;

}


/* =====================================================
   GIFT BOX
===================================================== */

.gift-box {

    margin-top: 20px;

    padding: 22px;

    border-radius: 25px;

    background:

        linear-gradient(
            135deg,
            #fff5f9,
            #ffe1ed
        );

    border:

        2px dashed
        #ee91b2;

}

.gift-box .gift-title {

    color: #d84d82;

    font-family: Georgia, serif;

    font-size: 23px;

    margin-bottom: 8px;

}

.gift-box .deepak {

    margin-top: 12px;

    color: #d4497d;

    font-family: Georgia, serif;

    font-size: 26px;

    font-style: italic;

}


/* =====================================================
   LETTER
===================================================== */

.letter h3 {

    text-align: center;

    font-family: Georgia, serif;

    color: #dd4e84;

    font-size: 31px;

    margin-bottom: 20px;

}

.letter h3::after {

    content: "♡";

    display: block;

    font-size: 23px;

    margin-top: 7px;

    color: #ef8caf;

}

.letter {

    font-size: 16px;

    line-height: 1.9;

}

.letter p {

    margin-bottom: 18px;

}


/* =====================================================
   CUTE CAKE
===================================================== */

.cake-section {

    text-align: center;

    padding: 35px 20px 25px;

}

.cake-title {

    font-family: Georgia, serif;

    color: #df4f87;

    font-size: 29px;

    margin-bottom: 22px;

}


/* Cake itself */

.cake {

    position: relative;

    width: 220px;

    height: 170px;

    margin: 0 auto 20px;

}


/* Top frosting */

.cake-top {

    position: absolute;

    left: 15px;

    top: 50px;

    width: 190px;

    height: 45px;

    background:

        linear-gradient(
            #ffd2e3,
            #ffb7d2
        );

    border-radius:

        50%
        50%
        25px
        25px;

    box-shadow:

        inset 0 -8px 0 #f39abd;

}


/* Cake body */

.cake-body {

    position: absolute;

    left: 15px;

    top: 72px;

    width: 190px;

    height: 75px;

    background:

        linear-gradient(
            90deg,
            #ffc6db,
            #ffe3ed,
            #ffc1d8
        );

    border-radius:

        10px
        10px
        25px
        25px;

    box-shadow:

        0 10px 20px
        rgba(
            190,
            65,
            115,
            0.2
        );

}


/* Cake cream drips */

.cream {

    position: absolute;

    top: 82px;

    width: 28px;

    height: 32px;

    background: #fff5fa;

    border-radius:
        0
        0
        20px
        20px;

}

.cream1 {
    left: 35px;
}

.cream2 {
    left: 82px;
}

.cream3 {
    left: 130px;
}

.cream4 {
    left: 166px;
}


/* Candles */

.candle {

    position: absolute;

    top: 17px;

    width: 13px;

    height: 42px;

    border-radius: 4px;

    background:

        repeating-linear-gradient(
            45deg,
            #ff8fb3 0 5px,
            #fff 5px 10px
        );

}

.candle1 {
    left: 65px;
}

.candle2 {
    left: 104px;
}

.candle3 {
    left: 143px;
}


/* Flames */

.flame {

    position: absolute;

    top: -4px;

    left: 50%;

    transform:
        translateX(-50%);

    width: 15px;

    height: 22px;

    background:

        radial-gradient(
            circle at 50% 70%,
            #fff4a8 0 25%,
            #ffbd45 26% 60%,
            #ff719e 61%
        );

    border-radius:

        50%
        50%
        50%
        0;

    transform:
        translateX(-50%)
        rotate(45deg);

    animation: flame 0.8s infinite alternate;

}

@keyframes flame {

    from {

        transform:
            translateX(-50%)
            rotate(40deg)
            scale(0.9);

    }

    to {

        transform:
            translateX(-50%)
            rotate(50deg)
            scale(1.1);

    }

}


/* Cake plate */

.plate {

    position: absolute;

    bottom: 3px;

    left: 0;

    width: 220px;

    height: 16px;

    border-radius: 50%;

    background: #ffffff;

    box-shadow:

        0 7px 15px
        rgba(
            160,
            60,
            100,
            0.18
        );

}


/* =====================================================
   WISH CARDS
===================================================== */

.wishes {

    display: grid;

    grid-template-columns:
        repeat(
            3,
            1fr
        );

    gap: 14px;

}

.wish {

    padding: 22px 12px;

    text-align: center;

    border-radius: 22px;

    background: #fff3f8;

    transition: 0.3s;

}

.wish:hover {

    transform:
        translateY(-6px)
        scale(1.02);

}

.wish-icon {

    display: block;

    font-size: 32px;

    margin-bottom: 8px;

}


/* =====================================================
   FINAL
===================================================== */

.final {

    text-align: center;

    padding: 45px 20px;

}

.final-heart {

    font-size: 65px;

    animation: heartbeat 1.5s infinite;

}

.final h3 {

    font-family: Georgia, serif;

    color: #dd4e84;

    font-size: 30px;

    margin: 15px 0;

}

.final-text {

    font-size: 18px;

    line-height: 1.9;

}


/* =====================================================
   MUSIC PLAYER
===================================================== */

.music {

    display: flex;

    align-items: center;

    gap: 15px;

    flex-wrap: wrap;

}

.music button {

    border: none;

    padding: 13px 22px;

    border-radius: 50px;

    background: #df4f87;

    color: white;

    font-weight: bold;

    cursor: pointer;

    box-shadow:

        0 8px 20px
        rgba(
            220,
            70,
            125,
            0.25
        );

}

.music button:hover {

    transform:
        scale(1.04);

}

.music-info {

    flex: 1;

}

.music-info small {

    color: #9c6079;

}

.progress {

    width: 100%;

    height: 6px;

    background: #f5c8d9;

    border-radius: 20px;

    overflow: hidden;

}

.progress-bar {

    width: 0%;

    height: 100%;

    background: #df4f87;

}


/* =====================================================
   OPENING SCREEN
===================================================== */

.opening {

    position: fixed;

    inset: 0;

    z-index: 100;

    display: flex;

    justify-content: center;

    align-items: center;

    padding: 25px;

    background:

        linear-gradient(
            135deg,
            #f48db2,
            #e8a5d0
        );

}

.opening-box {

    max-width: 430px;

    width: 100%;

    background: #fff7fb;

    padding: 40px 25px;

    border-radius: 35px;

    text-align: center;

    box-shadow:

        0 30px 70px
        rgba(
            80,
            20,
            50,
            0.25
        );

}

.opening-cake {

    font-size: 65px;

    animation: heartbeat 1.5s infinite;

}

.opening h2 {

    color: #dc4f83;

    font-family: Georgia, serif;

    margin: 15px 0;

}

.opening button {

    margin-top: 20px;

    border: none;

    padding: 14px 28px;

    border-radius: 50px;

    background: #df4f87;

    color: white;

    font-size: 16px;

    cursor: pointer;

}


/* =====================================================
   FOOTER
===================================================== */

footer {

    text-align: center;

    padding: 30px 10px;

    color: #956078;

}


/* =====================================================
   MOBILE RESPONSIVE
===================================================== */

@media(max-width: 850px) {

    .main-section {

        grid-template-columns: 1fr;

    }

    .photo-side {

        position: relative;

        top: 0;

    }

    .photo-wrapper {

        max-width: 520px;

        margin: auto;

    }

    .wishes {

        grid-template-columns:
            repeat(
                2,
                1fr
            );

    }

}


@media(max-width: 500px) {

    .container {

        width: 94%;

    }

    .card {

        padding: 20px;

        border-radius: 25px;

    }

    .hero {

        padding-top: 40px;

    }

    .hero h1 {

        font-size: 4.5rem;

    }

    .letter {

        font-size: 15.5px;

    }

    .wishes {

        grid-template-columns: 1fr;

    }

    .cake {

        transform: scale(0.9);

    }

}


/* =====================================================
   EXTRA CUTE EFFECT
===================================================== */

.blink-heart {

    animation:
        heartbeat 1.4s infinite;

}

</style>

</head>


<body>


<!-- =====================================================
     FLOATING DECORATIONS
===================================================== -->

<div
class="floating-heart"
style="left:5%;animation-duration:9s;">
💗
</div>

<div
class="floating-heart"
style="left:15%;animation-duration:12s;">
💕
</div>

<div
class="floating-heart"
style="left:28%;animation-duration:10s;">
🌸
</div>

<div
class="floating-heart"
style="left:43%;animation-duration:14s;">
💖
</div>

<div
class="floating-heart"
style="left:58%;animation-duration:11s;">
✨
</div>

<div
class="floating-heart"
style="left:73%;animation-duration:13s;">
💞
</div>

<div
class="floating-heart"
style="left:88%;animation-duration:10s;">
🎀
</div>



<!-- =====================================================
     OPENING SCREEN
===================================================== -->

<div
class="opening"
id="openingScreen">

    <div class="opening-box">

        <div class="opening-cake">
            🎂
        </div>

        <h2>
            A Little Birthday Surprise 💗
        </h2>

        <p>

            Something special has been made
            just for you, Ziya. 🌷✨

            <br><br>

            Open your birthday gift
            and let the little celebration begin. 🎀

        </p>

        <button
        id="openGift">

            Open Your Gift 💌

        </button>

    </div>

</div>



<!-- =====================================================
     MAIN
===================================================== -->

<div class="container">


<!-- =====================================================
     HERO
===================================================== -->

<header class="hero">

    <div class="hero-small">

        ✨ A LITTLE DIGITAL GIFT FROM DEEPAK ✨

    </div>


    <h1>

        ZIYA

    </h1>


    <h2>

        Happiest 19th Birthday! 🎂💗🌷

    </h2>


    <div class="hero-decoration">

        🎀 💕 🧸 ✨ 🌸 💗 🎂

    </div>

</header>



<!-- =====================================================
     MUSIC
===================================================== -->

<section class="card">

    <div class="music">

        <button id="musicButton">

            ⏸️ Birthday Song Playing

        </button>


        <div class="music-info">

            <b>

                🎶 A Birthday Melody for Ziya

            </b>

            <br>

            <small>

                A little melody playing especially
                for your birthday 💗

            </small>

        </div>

    </div>


    <div class="progress">

        <div
        class="progress-bar"
        id="progressBar">
        </div>

    </div>


    <audio
    id="birthdaySong"
    src="birthday_song.wav"
    loop>

    </audio>

</section>



<!-- =====================================================
     PHOTO + LETTER
===================================================== -->

<section class="main-section">


<!-- =====================================================
     LEFT SIDE PHOTO
===================================================== -->

<div class="photo-side">


    <div class="card">


        <div class="photo-wrapper">


            <img
            src="ziya.jpg"
            alt="Ziya's Birthday Photo">


            <div class="photo-heart">

                💗

            </div>


        </div>



        <!-- Gift -->

        <div class="gift-box">


            <div class="gift-title">

                🎁 A Special Gift For You

            </div>


            <p>

                This little website is a small
                birthday gift made especially
                for you. 🌸💗

            </p>


            <div class="deepak">

                With love & friendship,
                <br>

                Deepak 💌

            </div>


        </div>


    </div>


</div>



<!-- =====================================================
     RIGHT SIDE LETTER
===================================================== -->

<div class="card letter">


    <h3>

        💌 A Birthday Wish For You

    </h3>



    <p>

        As you step into 19, I hope life brings
        you countless reasons to smile 😊✨,
        dreams that come true 🌟💭, people who
        genuinely value you 🫶🏻❤️, and moments
        that become beautiful memories 🌸📸.

        Never forget how special you are 💕
        and how much happiness you bring into
        the lives of the people around you
        🥰🌷.

    </p>



    <p>

        No matter how much life changes
        🌍✨, I hope our friendship always
        remains one of those precious chapters
        📖💫 that we can look back on someday
        and smile about 😊🫂.

        Through every laugh 😂, every silly
        moment 🤭, every conversation 💬❤️,
        and every unforgettable memory 🥹✨,
        I'll always be grateful for this beautiful
        friendship. 🫶🏻👭💖🌸

    </p>



    <p>

        As you step into 19, I hope life brings
        you countless reasons to smile 😊✨,
        dreams that come true 🌟💭, people who
        genuinely value you 🫶🏻❤️, and beautiful
        moments that turn into unforgettable
        memories 🌸📸.

        Never forget how special you are 💕
        and how much happiness you bring into
        the lives of the people around you
        🥰🌷.

    </p>



    <p>

        Even though distance keeps us apart now
        🌍📍, I hope you always know that distance
        can never make a true friendship feel
        far away. 🫂❤️

        No matter how many miles are between us,
        the memories we've created, the laughs
        we've shared 😂💫, and the bond we have
        will always keep us connected.
        🫶🏻🔗💖

    </p>



    <p>

        Maybe we don't get to meet or talk as
        often as we wish 🌙📱, but some friendships
        don't need constant conversations to remain
        strong. 🌸🤝❤️

        You will always have a special place in
        my heart, no matter where life takes us.
        🥹💗✨

    </p>



    <p>

        I hope someday we look back at this
        long-distance chapter 📖🌍 and smile at
        how we managed to stay close despite
        being far apart. 🫂😊💫

        Miles may separate us, but they will never
        change the beautiful friendship we share.
        ❤️🫶🏻🌏✨

    </p>


</div>

</section>



<!-- =====================================================
     CAKE
===================================================== -->

<section class="card cake-section">


    <div class="cake-title">

        🎂 Make A Birthday Wish 🎂

    </div>


    <div class="cake">


        <!-- Candles -->

        <div class="candle candle1">

            <div class="flame"></div>

        </div>


        <div class="candle candle2">

            <div class="flame"></div>

        </div>


        <div class="candle candle3">

            <div class="flame"></div>

        </div>


        <!-- Cake -->

        <div class="cake-top"></div>

        <div class="cake-body"></div>


        <!-- Cream -->

        <div class="cream cream1"></div>

        <div class="cream cream2"></div>

        <div class="cream cream3"></div>

        <div class="cream cream4"></div>


        <!-- Plate -->

        <div class="plate"></div>


    </div>


    <p>

        🕯️ Close your eyes, make a wish,
        and let your dreams find their way
        to you. ✨💗

    </p>


</section>



<!-- =====================================================
     BIRTHDAY WISHES
===================================================== -->

<section class="card">


    <h3 style="text-align:center;color:#df4f87;">

        🎀 Little Wishes For Your 19th 🎀

    </h3>


    <div class="wishes">


        <div class="wish">

            <span class="wish-icon">
                😊
            </span>

            Countless reasons to smile

        </div>


        <div class="wish">

            <span class="wish-icon">
                🌟
            </span>

            Dreams that come true

        </div>


        <div class="wish">

            <span class="wish-icon">
                🫶🏻
            </span>

            People who genuinely value you

        </div>


        <div class="wish">

            <span class="wish-icon">
                🌸
            </span>

            Beautiful memories

        </div>


        <div class="wish">

            <span class="wish-icon">
                🌍
            </span>

            Wonderful adventures

        </div>


        <div class="wish">

            <span class="wish-icon">
                💗
            </span>

            A year full of happiness

        </div>


    </div>

</section>



<!-- =====================================================
     FINAL MESSAGE
===================================================== -->

<section class="card final">


    <div class="final-heart">

        💗

    </div>


    <h3>

        Once Again, Happiest Birthday Ziya! 🎂

    </h3>


    <p class="final-text">

        May your 19th year be filled with
        beautiful moments, wonderful people,
        exciting opportunities and countless
        reasons to smile. 🌷✨

        <br><br>

        May your dreams become plans,
        your plans become achievements,
        and your achievements become
        beautiful memories. 🌟💭

        <br><br>

        And even though distance has placed
        miles between us 🌍, I hope the friendship,
        memories and happiness we've shared
        always remain close. 🫂❤️

        <br><br>

        <b>

            Enjoy your beautiful day, Ziya! 🎀
            🎂🌸💗✨

        </b>

    </p>


    <div
    style="
    margin-top:25px;
    font-size:30px;
    ">

        🧸 🎀 💗 🌷 ✨ 🎂 💕

    </div>


</section>



<!-- =====================================================
     FOOTER
===================================================== -->

<footer>

    Made with 💗, memories and a lot of birthday wishes

    <br>

    Especially for <b>Ziya</b> — from <b>Deepak</b> 💌

</footer>


</div>



<!-- =====================================================
     JAVASCRIPT
===================================================== -->

<script>


/* =====================================================
   MUSIC
===================================================== */

const song =
document.getElementById(
    "birthdaySong"
);


const musicButton =
document.getElementById(
    "musicButton"
);


const opening =
document.getElementById(
    "openingScreen"
);


const openGift =
document.getElementById(
    "openGift"
);


const progressBar =
document.getElementById(
    "progressBar"
);


/*
   Browsers don't normally allow
   websites to autoplay sound before
   the visitor interacts with them.

   Therefore the music begins as soon
   as she presses "Open Your Gift".
*/


async function playBirthdayMusic() {

    try {

        await song.play();

        musicButton.innerHTML =
            "⏸️ Birthday Song Playing";

    }

    catch (error) {

        musicButton.innerHTML =
            "▶️ Play Birthday Song";

    }

}


/* Open the birthday website */

openGift.addEventListener(
    "click",
    async function() {

        opening.style.display = "none";

        await playBirthdayMusic();

    }
);


/* Music play / pause */

musicButton.addEventListener(
    "click",
    async function() {

        if (song.paused) {

            await song.play();

            musicButton.innerHTML =
                "⏸️ Birthday Song Playing";

        }

        else {

            song.pause();

            musicButton.innerHTML =
                "▶️ Play Birthday Song";

        }

    }
);


/* Music progress */

song.addEventListener(
    "timeupdate",
    function() {

        if (song.duration) {

            const percentage =
                (
                    song.currentTime /
                    song.duration
                ) * 100;

            progressBar.style.width =
                percentage + "%";

        }

    }
);


</script>


</body>
</html>

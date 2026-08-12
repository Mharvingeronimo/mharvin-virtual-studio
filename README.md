[Uploading index.html…]()
<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Mharvin Virtual Studio</title>

<style>

/* =====================================================
   RESET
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
    background: linear-gradient(rgba(8,8,8,0.85), rgba(8,8,8,0.85)), url("671176863_1492720149217606_3029576187146305119_n.jpg") center/cover no-repeat fixed;
    color: white;
    font-family: Arial, Helvetica, sans-serif;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
}


/* =====================================================
   NAVIGATION
===================================================== */

nav {
    position: fixed;
    top: 0;
    left: 0;

    width: 100%;
    height: 80px;

    display: flex;
    align-items: center;
    justify-content: space-between;

    padding: 0 6%;

    z-index: 1000;

    background: rgba(0,0,0,0.45);
    backdrop-filter: blur(15px);

    border-bottom: 1px solid rgba(255,255,255,0.08);
}

.logo {
    font-size: 20px;
    font-weight: bold;

    letter-spacing: 5px;
}

.nav-links {
    display: flex;
    gap: 30px;
}

.nav-links button {
    background: none;
    border: none;

    color: white;

    font-size: 12px;
    letter-spacing: 2px;

    cursor: pointer;

    transition: 0.3s;
}

.nav-links button:hover {
    opacity: 0.5;
}


/* =====================================================
   PAGES
===================================================== */

.page {
    display: none;
    min-height: 100vh;
}

.page.active {
    display: block;
}


/* =====================================================
   HOME
===================================================== */

.hero {

    height: 100vh;

    display: flex;
    align-items: center;

    padding: 0 8%;

    background:
        linear-gradient(
            90deg,
            rgba(0,0,0,0.9),
            rgba(0,0,0,0.3)
        ),
        url("vhin/20628f5431956a94c2da743477aaf63a.jpg");

    background-size: cover;
    background-position: center;
}

.hero-content {
    max-width: 750px;
}

.small-title {
    font-size: 12px;
    letter-spacing: 5px;
    color: #aaa;

    margin-bottom: 25px;
}

.hero h1 {

    font-size: clamp(50px, 8vw, 110px);

    line-height: 0.9;

    margin-bottom: 30px;

    position: relative;

    /* shiny light-sweep effect */
    background: linear-gradient(90deg, #ffffff 20%, #000000 45%, #ffffff 70%);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
    background-size: 200% 100%;
    animation: shine 3s linear infinite;
}

.hero-description {

    max-width: 550px;

    color: #bbb;

    line-height: 1.8;

    margin-bottom: 35px;
}

.main-button {

    display: inline-block;

    padding: 16px 30px;

    border: 1px solid white;

    background: transparent;

    color: white;

    cursor: pointer;

    text-decoration: none;

    font-size: 11px;

    letter-spacing: 3px;

    transition: 0.3s;
}

.main-button:hover {

    background: white;

    color: black;
}

.book-button {
    display: inline-block;
    padding: 12px 20px;
    background: #ffd966;
    color: #0a0a0a;
    font-weight: 700;
    letter-spacing: 2px;
    border-radius: 6px;
    text-decoration: none;
    transition: 0.25s;
}

.book-button:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(0,0,0,0.25);
}

.hero .book-button {
    margin-left: 14px;
}

@media(max-width:768px) {
    .book-button {
        padding: 10px 14px;
        font-size: 13px;
    }

    .hero {
        padding: 0 20px;
    }

    .hero-content {
        max-width: 100%;
    }

    .main-button,
    .book-button {
        width: 100%;
        text-align: center;
        min-width: 0;
    }

    .hero .book-button {
        margin-left: 0;
        margin-top: 12px;
        display: block;
    }

    .modal-content {
        width: auto;
        max-width: calc(100% - 30px);
        margin: 0 15px;
        padding: 18px;
    }

    .modal-actions {
        flex-direction: column;
        align-items: stretch;
    }

    .modal-actions button {
        width: 100%;
    }

    .modal-content input[type="text"],
    .modal-content input[type="tel"],
    .modal-content input[type="date"],
    .modal-content textarea,
    .modal-content select {
        font-size: 14px;
    }

    .bookings-page {
        flex-direction: column;
        padding: 90px 6% 60px;
    }

    .calendar,
    .booking-list {
        width: 100%;
    }

    .gallery-page {
        padding: 100px 20px 70px;
    }

    .photo-grid {
        columns: 1 100%;
    }

    .video-grid {
        grid-template-columns: 1fr;
    }
}

/* shine animation keyframes */
@keyframes shine {
    0% {
        background-position: -100% 0;
    }
    100% {
        background-position: 200% 0;
    }
}


/* =====================================================
   PORTFOLIO
===================================================== */

.portfolio {

    padding: 130px 6%;
}

.section-title {

    margin-bottom: 60px;
}

.section-title p {

    font-size: 11px;

    letter-spacing: 5px;

    color: #888;

    margin-bottom: 15px;
}

.section-title h2 {

    font-size: clamp(40px, 6vw, 75px);
}


/* =====================================================
   CATEGORY GRID
===================================================== */

.category-grid {

    display: grid;

    grid-template-columns: repeat(2, 1fr);

    gap: 20px;
}

.category {

    height: 500px;

    position: relative;

    overflow: hidden;

    background-size: cover;

    background-position: center;

    cursor: pointer;

    transition: 0.5s;
}


/* CHANGE THESE IMAGES */

.wedding {
    background-image:
    url("my edited files/wedding/DSC04261.JPG");
    backdrop-filter: blur(100px);
}

.birthday {
    background-image:
    url("my edited files/birtday/484320780_1184193620070262_6112218978487286499_n.jpg");
}

.concert {
    background-image:
    url("my edited files/event/471344866_1093007729503401_4810243279799651894_n.jpg");
}

.predebut {
    background-image:
    url("my edited files/predebut/483099918_1183787850110839_8212573603976371074_n.jpg");
}

/* new category cover placeholders */
.people-focused {
    background-image: url("my edited files/portrait/716611280_1537083658114588_9189183147439491709_n (1).jpg");
}
.man-made {
    background-image: url("my edited files/structural/486019395_1188378539651770_2245058113562342159_n.jpg");
}
.commercial {
    background-image: url("my edited files/fashion/483067945_1183784596777831_6465536188888537003_n.jpg");
}
.nature-focused {
    background-image: url("my edited files/sports/485765554_1186429176513373_3025273725507151296_n.jpg");
}


.category::after {

    content: "";

    position: absolute;

    inset: 0;

    background:
        linear-gradient(
            transparent 20%,
            rgba(0,0,0,0.9)
        );
}

.category:hover {

    transform: scale(0.98);
}

.category-info {

    position: absolute;

    bottom: 35px;

    left: 35px;

    z-index: 2;
}

.category-number {

    color: #999;

    font-size: 12px;

    letter-spacing: 3px;
}

.category-info h3 {

    font-size: 45px;

    margin: 8px 0;
}

.category-info span {

    font-size: 11px;

    letter-spacing: 2px;

    color: #ccc;
}

.wedding-slideshow {

    position: relative;

    width: 350px;

    height: 300px;

    margin-bottom: 20px;

    overflow: hidden;

    border-radius: 18px;

}

.wedding-slide {

    position: absolute;

    inset: 0;

    width: 100%;

    height: 100%;

    object-fit: cover;

    opacity: 0;

    transition: opacity 0.5s ease;

}

.wedding-slide.active,
.concert-slide.active {

    opacity: 1;

}

.concert-slideshow {

    position: relative;

    width: 350px;

    height: 300px;

    margin-bottom: 20px;

    overflow: hidden;

    border-radius: 18px;

}

.concert-slide {

    position: absolute;

    inset: 0;

    width: 100%;

    height: 100%;

    object-fit: cover;

    opacity: 0;

    transition: opacity 0.4s ease;

}


/* =====================================================
   GALLERY PAGE
===================================================== */

.gallery-page {

    padding: 150px 6% 100px;
}

.gallery-header {

    max-width: 800px;

    margin-bottom: 70px;
}

.back-button {

    background: none;

    border: none;

    color: #aaa;

    cursor: pointer;

    font-size: 12px;

    letter-spacing: 2px;

    margin-bottom: 40px;
}

.back-button:hover {
    color: white;
}

.gallery-header h1 {

    font-size: clamp(60px, 10vw, 130px);

    line-height: 0.85;

    margin-bottom: 25px;
}

.gallery-header p {

    color: #999;

    line-height: 1.7;
}


/* =====================================================
   PHOTO GRID
===================================================== */

.photo-grid {

    columns: 3 280px;

    column-gap: 15px;
}

.photo {

    width: 100%;

    max-width: 100%;

    height: auto;

    display: block;

    margin-bottom: 15px;

    cursor: pointer;

    transition: 0.4s;
}

.photo:hover {

    opacity: 0.7;

    transform: scale(0.99);
}


/* =====================================================
   VIDEO SECTION
===================================================== */

.video-section {

    margin-top: 120px;
}

.video-section h2 {

    font-size: 55px;

    margin-bottom: 40px;
}

.video-grid {

    display: grid;

    grid-template-columns: repeat(2, 1fr);

    gap: 20px;
}

.video-grid video {

    width: 100%;

    background: #111;
}


/* =====================================================
   LIGHTBOX
===================================================== */

.lightbox {

    display: none;

    position: fixed;

    inset: 0;

    z-index: 3000;

    background: rgba(0,0,0,0.95);

    align-items: center;

    justify-content: center;
}

.lightbox.active {

    display: flex;
}

.lightbox img {

    max-width: 90%;

    max-height: 90%;

    object-fit: contain;
}

/* Booking modal */
.modal {
    display: none;
    position: fixed;
    inset: 0;
    z-index: 4500;
    background: rgba(238, 233, 233, 0.75);
    align-items: center;
    justify-content: center;
    padding: 30px;
}
.modal.active {
    display: flex;
}
.modal-content {
    background: #0b0b0b;
    color: #fff;
    width: 100%;
    max-width: 560px;
    border-radius: 12px;
    padding: 20px 22px;
    position: relative;
    box-shadow: 0 10px 40px rgba(0,0,0,0.6);
}
.modal-close {
    position: absolute;
    right: 16px;
    top: 8px;
    font-size: 28px;
    color: #ddd;
    cursor: pointer;
}
.modal-content h2 {
    margin-bottom: 10px;
}
.modal-content label { display:block; margin:8px 0; color:#ddd; }
.modal-content input[type="text"], .modal-content input[type="tel"], .modal-content input[type="date"], .modal-content textarea, .modal-content select {
    width: 100%;
    padding: 8px 10px;
    margin-top: 6px;
    border-radius: 6px;
    border: 1px solid #222;
    background: #0f0f0f;
    color: #fff;
}
.modal-actions { display:flex; gap:10px; margin-top:14px; justify-content:flex-end; }


.close {

    position: absolute;

    top: 25px;

    right: 35px;

    font-size: 40px;

    color: white;

    cursor: pointer;
}

.light-prev,
.light-next {

    position: absolute;

    top: 50%;

    transform: translateY(-50%);

    background: none;

    border: none;

    color: white;

    font-size: 50px;

    cursor: pointer;
}

.light-prev {
    left: 30px;
}

.light-next {
    right: 30px;
}


/* =====================================================
   ABOUT
===================================================== */

.about {

    padding: 150px 8%;

    background: #111;
}

.about h2 {

    font-size: clamp(45px, 6vw, 80px);

    line-height: 1;

    margin-bottom: 30px;
}

.about p {

    max-width: 600px;

    color: #aaa;

    line-height: 1.8;
}


/* =====================================================
   CONTACT
===================================================== */

.contact {

    padding: 150px 20px;

    text-align: center;
}

.contact h2 {

    font-size: clamp(50px, 7vw, 100px);

    margin-bottom: 20px;
}

.contact p {

    color: #999;

    margin-bottom: 35px;
}


/* =====================================================
   FOOTER
===================================================== */

footer {

    padding: 30px;

    text-align: center;

    border-top: 1px solid #222;

    color: #555;

    font-size: 11px;

    letter-spacing: 2px;
}


/* =====================================================
   MOBILE
===================================================== */

@media(max-width: 768px) {

    nav {
        height: 70px;
    }

    .nav-links {
        display: none;
    }

    .hero {
        padding: 0 25px;
    }

    .hero h1 {
        font-size: 55px;
    }

    .portfolio {
        padding: 100px 20px;
    }

    .category-grid {
        grid-template-columns: 1fr;
    }

    .category {
        height: 300px;
    }

    .category-info h3 {
        font-size: 35px;
    }

    .gallery-page {
        padding: 120px 20px 70px;
    }

    .gallery-header h1 {
        font-size: 65px;
    }

    .photo-grid {
        columns: 2 150px;
    }

    .video-grid {
        grid-template-columns: 1fr;
    }

    .video-section h2 {
        font-size: 40px;
    }

}


/* VERY SMALL PHONE */

@media(max-width: 450px) {

    .photo-grid {
        columns: 1;
    }

    .main-button,
    .book-button {
        font-size: 12px;
        padding: 10px 12px;
    }

    nav {
        padding: 0 15px;
    }

    .modal-content {
        padding: 16px;
    }

    .gallery-header h1 {
        font-size: 50px;
    }

    .hero h1 {
        font-size: 45px;
    }

}

/* =====================================================
   BOOKINGS / CALENDAR
===================================================== */

.bookings-page {
    padding: 140px 6% 80px;
    display: flex;
    gap: 30px;
    align-items: flex-start;
}

.calendar {
    width: 380px;
    background: #0b0b0b;
    padding: 18px;
    border-radius: 12px;
    border: 1px solid #222;
}

.calendar .month-header {
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:10px;
}

.calendar .grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 6px;
}

.calendar .cell {
    background: #0f0f0f;
    color: #ddd;
    min-height: 60px;
    border-radius: 8px;
    padding: 8px;
    font-size: 13px;
    position: relative;
    cursor: pointer;
}

.calendar .cell.booked {
    box-shadow: inset 0 0 0 3px rgba(255,0,0,0.12);
}

.calendar .cell .dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #ff4d4d;
    position: absolute;
    right: 8px;
    top: 8px;
}

.booking-list {
    flex:1;
    max-width: 680px;
    background: #0b0b0b;
    padding: 18px;
    border-radius: 12px;
    border: 1px solid #222;
}

.booking-item {
    border-bottom: 1px solid #161616;
    padding: 10px 0;
}

.booking-item:last-child { border-bottom: none; }

</style>

</head>


<body>


<!-- =====================================================
     NAVIGATION
===================================================== -->

<nav>

    <div class="logo">
        Mharvin Virtual Studio
    </div>

    <div class="nav-links">

        <button onclick="showPage('home')">
            HOME
        </button>

        <button onclick="showPage('home')">
            PORTFOLIO
        </button>

        <button onclick="showPage('about')">
            ABOUT
        </button>

        <button onclick="showPage('contact')">
            CONTACT
        </button>

        <button onclick="showPage('bookings')">
            BOOKINGS
        </button>

    </div>

    <button class="book-button" onclick="openBookingModal()">
        BOOK NOW
    </button>

</nav>



<!-- =====================================================
     HOME PAGE
===================================================== -->

<div id="home" class="page active">

    <section class="hero">

        <div class="hero-content">

            <p class="small-title">
                PHOTOGRAPHER • VIDEOGRAPHER • EDITOR • DRONE OPERATOR • PHOTOBOOTH
            </p>

            <h1>
                Capturing<br>
                Moments.
            </h1>

            <p class="hero-description">

                Professional photography and videography
                for weddings, birthdays, concerts,
                pre-debut and special events.

            </p>

            <button
                class="main-button"
                onclick="scrollToPortfolio()">

                VIEW MY WORK

            </button>

            <button
                class="book-button"
                onclick="openBookingModal()">

                BOOK NOW

            </button>

        </div>

    </section>


    <!-- PORTFOLIO -->

    <section id="portfolio" class="portfolio">

        <div class="section-title">

            <p>
                SELECTED WORK
            </p>

            <h2>
                My Portfolio
            </h2>

        </div>


        <div class="category-grid">


            <!-- WEDDING -->

            <div
                class="category wedding"
                onclick="showGallery('wedding')">

                <div class="category-info">

                    <div class="wedding-slideshow">
                        
                        <img src="my edited files/wedding/DSC04215.JPG" class="wedding-slide active">
                        <img src="my edited files/wedding/DSC04225.JPG" class="wedding-slide">
                        <img src="my edited files/wedding/DSC04261.JPG" class="wedding-slide">
                        <img src="my edited files/wedding/DSC04260.JPG" class="wedding-slide">
                        <img src="my edited files/wedding/DSC04259.JPG" class="wedding-slide">
                        <img src="my edited files/wedding/DSC04262.JPG" class="wedding-slide">
                        <img src="my edited files/wedding/DSC04263.JPG" class="wedding-slide">
                        <img src="my edited files/wedding/DSC04270.JPG" class="wedding-slide">

                    </div>

                    <div class="category-number">
                        01
                    </div>

                    <h3>
                        WEDDING
                    </h3>

                    <span>
                        VIEW GALLERY →
                    </span>

                </div>

            </div>


            <!-- BIRTHDAY -->

            <div
                class="category birthday"
                onclick="showGallery('birthday')">

                <div class="category-info">

                    <div class="category-number">
                        02
                    </div>

                    <h3>
                        BIRTHDAY
                    </h3>

                    <span>
                        VIEW GALLERY →
                    </span>

                </div>

            </div>

            <!-- PEOPLE-FOCUSED -->

            <div
                class="category people-focused"
                onclick="showGallery('people-focused')">

                <div class="category-info">

                    <div class="category-number">
                        07
                    </div>

                    <h3>
                        PEOPLE - FOCUSED PHOTOS
                    </h3>

                    <span>
                        VIEW GALLERY →
                    </span>

                </div>

            </div>

            <!-- MAN-MADE -->

            <div
                class="category man-made"
                onclick="showGallery('man-made')">

                <div class="category-info">

                    <div class="category-number">
                            08
                    </div>

                    <h3>
                        MAN-MADE STRUCTURE
                    </h3>

                    <span>
                        VIEW GALLERY →
                    </span>

                </div>

            </div>

            <!-- COLLABORATION -->

            <div
                class="category commercial"
                onclick="showGallery('commercial')">

                <div class="category-info">


                    <div class="wedding-slideshow">
                        
                        <img src="my edited files/fashion/483067945_1183784596777831_6465536188888537003_n.jpg" class="wedding-slide active">
                        <img src="my edited files/fashion/483102060_1183784593444498_1143070437665923574_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/483103194_1183784456777845_790785830510814625_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/483104783_1183784390111185_5208596418213838348_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/483572212_1183784453444512_3970366420562301726_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/484284956_1183784516777839_1374376366902856644_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/484366400_1186772276479063_8275683278304206094_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/484571902_1183784476777843_7689435114459445928_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/484809299_1186772246479066_3449571812714152328_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/484845865_1183784430111181_3165874910679731010_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/484859169_1186772253145732_3289665509446241129_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/485281239_1186772293145728_2313828445366677845_n.jpg" class="wedding-slide">
                        <img src="my edited files/fashion/485686405_1186772283145729_3899298762880281455_n.jpg" class="wedding-slide">


    

                        </div>
                    

                    <div class="category-number">
                        05
                    </div>

                    <h3>
                        FASHION
                    </h3>

                    <span>
                        VIEW GALLERY →
                    </span>

                </div>

            </div>

            <!-- NATURE-FOCUSED -->

            <div
                class="category nature-focused"
                onclick="showGallery('nature-focused')">

                <div class="category-info"> 

                    <div class="wedding-slideshow">
                        
                        <img src="my edited files/sports/485148083_1186764753146482_5970632284941957631_n.jpg" class="wedding-slide active">
                        <img src="my edited files/sports/485163108_1186756489813975_5602257496686602375_n.jpg" class="wedding-slide">
                        <img src="my edited files/sports/485169071_1186429793179978_6143977624395875375_n.jpg" class="wedding-slide">
                        <img src="my edited files/sports/485176833_1186765259813098_1641325888624128518_n.jpg" class="wedding-slide">
                        <img src="my edited files/sports/485618065_1186756786480612_3834637443278268383_n.jpg" class="wedding-slide">
                        <img src="my edited files/sports/485675559_1186764749813149_5255144404301344287_n.jpg" class="wedding-slide">
                        <img src="my edited files/sports/485675865_1186756809813943_2014313291580725554_n.jpg" class="wedding-slide">
                        <img src="my edited files/sports/485745793_1186756559813968_6039477838411073906_n.jpg" class="wedding-slide">

                    </div>

                    <div class="category-number">
                        06
                    </div>

                    <h3>
                        SPORTS
                    </h3>

                    <span>
                        VIEW GALLERY →
                    </span>

                </div>

            </div>


            <!-- CONCERT -->

            <div
                class="category concert"
                onclick="showGallery('concert')">

                <div class="category-info">

                    <div class="concert-slideshow">
                        <img src="22332/1P5A5686.jpg" class="wedding-slide">
                        <img src="my edited files/event/._471180014_1093007999503374_4474431643049716778_n.jpg" class="wedding-slide">
                        
                    </div>

                    <div class="category-number">
                        03
                    </div>

                    <h3>
                        CONCERT
                    </h3>

                    <span>
                        VIEW GALLERY →
                    </span>

                </div>

            </div>


            <!-- PRE-DEBUT -->

            <div
                class="category predebut"
                onclick="showGallery('predebut')">

                <div class="category-info">

                    <div class="wedding-slideshow">
                        <img class="wedding-slide active" src="my edited files/predebut/483067848_1183787970110827_950017658523386668_n.jpg">
                        <img class="wedding-slide" src="my edited files/predebut/483099918_1183787850110839_8212573603976371074_n.jpg">
                        <img class="wedding-slide" src="my edited files/predebut/483101526_1183787960110828_4805686125137498727_n.jpg">
                        <img class="wedding-slide" src="my edited files/predebut/483103429_1183787666777524_1749452422884786303_n.jpg">
                        <img class="wedding-slide" src="my edited files/predebut/484337360_1183787653444192_4421653807648611078_n.jpg">
                        <img class="wedding-slide" src="my edited files/predebut/484363140_1183787616777529_7628772909693813123_n.jpg">
                        <img class="wedding-slide" src="my edited files/predebut/484546405_1183787920110832_8062261221375714522_n.jpg">
                        <img class="wedding-slide" src="my edited files/predebut/484580116_1183787776777513_3629486431915043008_n.jpg">
                        <img class="wedding-slide" src="my edited files/predebut/484592893_1183787573444200_1634524583526945119_n.jpg">
                        <img class="wedding-slide" src="my edited files/predebut/484798800_1183787606777530_7629327781371667293_n.jpg">
                    </div>

                    <div class="category-number">
                        04
                    </div>

                    <h3>
                        PRE-DEBUT
                    </h3>

                    <span>
                        VIEW GALLERY →
                    </span>

                </div>

            </div>


        </div>

    </section>


    <!-- ABOUT -->

    <section id="about" class="about">

        <div class="section-title">

            <p>
                ABOUT ME
            </p>

            <h2>
                Photographer.<br>
                Videographer.<br>
                Storyteller.
            </h2>

        </div>

        <p>

            I capture authentic moments and transform
            them into photographs and cinematic films
            that tell meaningful stories.

        </p>

    </section>


    <!-- CONTACT -->

    <section id="contact" class="contact">

        <p class="small-title">
            LET'S WORK TOGETHER
        </p>

        <h2>
            Have an event?
        </h2>

        <p>
            Let's create something unforgettable.
        </p>

        <p>
            Facebook: <a href="https://your-new-link.com" target="_blank" rel="noreferrer" style="color: white; text-decoration: underline;">facebook.com/mharvinphotography</a>
        </p>

        <p>
            UAE: +971 559 424 886<br>
            Philippines: +63 935 731 8544
        </p>

        <a
            class="main-button"
            href="https://your-new-link.com"
            target="_blank"
            rel="noreferrer">

            CONTACT ON WHATSAPP

        </a>

    </section>

</div>


<!-- =====================================================
     BOOKINGS PAGE
===================================================== -->

<div id="bookings" class="page">

<section class="bookings-page">

    <div class="calendar" id="calendarRoot">
        <div class="month-header">
            <button class="main-button" id="prevMonth">◀</button>
            <div id="monthLabel" style="font-weight:700"></div>
            <button class="main-button" id="nextMonth">▶</button>
        </div>

        <div class="grid" id="calendarGrid">
            <!-- day names and date cells rendered by JS -->
        </div>

    </div>

    <div class="booking-list" id="bookingList">
        <p class="small-title">BOOKINGS</p>
        <h2 id="selectedDateLabel">Select a date</h2>
        <div id="bookingsForDate">
            <p style="color:#999">No date selected.</p>
        </div>
    </div>

</section>

</div>

<!-- =====================================================
     BOOKING MODAL
===================================================== -->

<div id="bookingModal" class="modal" aria-hidden="true">
    <div class="modal-content">
        <span class="modal-close" onclick="closeBookingModal()">×</span>
        <h2>Book Now</h2>

        <form id="bookingForm" onsubmit="submitBooking(event)">

            <label>Services</label>
            <label><input type="checkbox" name="service" value="Photography" checked> Photography</label>
            <label><input type="checkbox" name="service" value="Videography"> Videography</label>

            <label>Event Type
                <select name="eventType">
                    <option>Wedding</option>
                    <option>Birthday</option>
                    <option>Concert</option>
                    <option>Pre-Debut</option>
                    <option>Commercial Photos</option>
                    <option>Man-Made Structure Photos</option>
                    <option>People-Focused Photos</option>
                    <option>Lifestyle-Focus Photos</option>
                    <option>Nature-Focused Photos</option>
                </select>
            </label>


            <label>Name *
                <input type="text" name="name" placeholder="Your name" required>
            </label>

            <label>Phone *
                <input type="tel" name="phone" placeholder="+971..." required>
            </label>

            <label>Location
                <input type="text" name="location" placeholder="Event location / venue">
            </label>

            <label>Preferred Date
                <input type="date" name="date">
            </label>

            <label>Preferred Time
                <input type="time" name="time">
            </label>

            <label>Additional details
                <textarea name="details" rows="3" placeholder="Message / requirements"></textarea>
            </label>

            <p id="bookingSuccessMessage" style="display:none; color:#a6ff8f; margin-top:12px;">Booking received — we will contact you soon.</p>

            <div class="modal-actions">
                <button type="submit" class="main-button">Send Booking (WhatsApp + Messenger)</button>
                <button type="button" class="main-button" onclick="closeBookingModal()">Cancel</button>
            </div>

        </form>

    </div>
</div>


<!-- =====================================================
     WEDDING PAGE
===================================================== -->

<div id="wedding" class="page">

<section class="gallery-page">

    <div class="gallery-header">

        <button
            class="back-button"
            onclick="showPage('home')">

            ← BACK TO PORTFOLIO

        </button>

        <p class="small-title">
            PHOTOGRAPHY & VIDEOGRAPHY
        </p>

        <h1>
            WEDDING
        </h1>

        <p>
            Capturing love, emotions and unforgettable
            moments from your special day.
        </p>

    </div>


    <div class="photo-grid">

        <img class="photo"
             src="22332/1P5A5166.jpg">

        <img class="photo"
             src="22332/1P5A5167.jpg">

        <img class="photo"
             src="22332/1P5A5514.jpg">

        <img class="photo"
             src="22332/1P5A5183.jpg">

        <img class="photo"
             src="22332/1P5A5173.jpg">

        <img class="photo"
             src="22332/1P5A5552.jpg">

        <img class="photo"
             src="22332/1P5A5556.jpg">

             <img class="photo"
             src="22332/1P5A5686.jpg">

    </div>


    <div class="video-section">

        <p class="small-title">
            CINEMATIC FILMS
        </p>

        <h2>
            Wedding Films
        </h2>

        <div class="video-grid">

            <video controls>
                <source
                    src="videos/wedding/01.mp4"
                    type="video/mp4">
            </video>

            <video controls>
                <source
                    src="videos/wedding/02.mp4"
                    type="video/mp4">
            </video>

        </div>

    </div>

</section>

</div>



<!-- =====================================================
     BIRTHDAY PAGE
===================================================== -->

<div id="birthday" class="page">

<section class="gallery-page">

    <div class="gallery-header">

        <button
            class="back-button"
            onclick="showPage('home')">

            ← BACK TO PORTFOLIO

        </button>

        <p class="small-title">
            PHOTOGRAPHY & VIDEOGRAPHY
        </p>

        <h1>
            BIRTHDAY
        </h1>

        <p>
            Celebrating life, happiness and memorable moments.
        </p>

    </div>


    <div class="photo-grid">

        <img class="photo"
             src="my edited files/birtday/483099401_1184193653403592_5693362751123632439_n.jpg">

        <img class="photo"
             src="my edited files/birtday/484178454_1182959113527046_6344069320635960917_n.jpg">

        <img class="photo"
             src="my edited files/birtday/484320780_1184193620070262_6112218978487286499_n.jpg">

        <img class="photo"
             src="my edited files/birtday/493323295_9923088707713286_6991059602340826542_n.jpg">

        <img class="photo"
             src="my edited files/birtday/493325457_9923088494379974_67430038542719664_n.jpg">

        <img class="photo"
             src="my edited files/birtday/493854798_9923088611046629_3226524869801691905_n.jpg">

              <img class="photo"
             src="my edited files/birtday/494029554_9923088641046626_3614508194796808763_n.jpg">

        <img class="photo"
             src="my edited files/birtday/494031087_9918877058134451_2040859317298921490_n.jpg">

        <img class="photo"
             src="my edited files/birtday/494059638_9923088624379961_3888307671747671513_n.jpg">

              <img class="photo"
             src="my edited files/birtday/494086354_9923088661046624_5668873799739871224_n.jpg">

        <img class="photo"
             src="my edited files/birtday/494089769_9923088751046615_1013226381342773847_n.jpg">

        <img class="photo"
             src="my edited files/birtday/494186196_9923088634379960_3806426887133774561_n.jpg">

              <img class="photo"
             src="my edited files/birtday/494256043_9918877088134448_3291732045834829291_n.jpg">

        <img class="photo"
             src="my edited files/birtday/494285005_9923088421046648_4782435213438909092_n.jpg">

        <img class="photo"
             src="">

    </div>


    <div class="video-section">

        <p class="small-title">
            BIRTHDAY FILMS
        </p>

        <h2>
            Event Highlights
        </h2>

        <div class="video-grid">

            <video controls>
                <source
                    src="videos/birthday/01.mp4"
                    type="video/mp4">
            </video>

            <video controls>
                <source
                    src="videos/birthday/02.mp4"
                    type="video/mp4">
            </video>

        </div>

    </div>

</section>

</div>



<!-- =====================================================
     CONCERT PAGE
===================================================== -->

<div id="concert" class="page">

<section class="gallery-page">

    <div class="gallery-header">

        <button
            class="back-button"
            onclick="showPage('home')">

            ← BACK TO PORTFOLIO

        </button>

        <p class="small-title">
            LIVE EVENT PHOTOGRAPHY
        </p>

        <h1>
            CONCERT
        </h1>

        <p>
            Energy, lights and unforgettable live performances.
        </p>

    </div>


    <div class="photo-grid">

        <img class="photo" src="my edited files/event/471180014_1093007999503374_4474431643049716778_n.jpg">
        <img class="photo" src="my edited files/event/471270730_1094494156021425_6110191837287031199_n.jpg">
        <img class="photo" src="my edited files/event/471307895_1094494082688099_4800613761001032212_n.jpg">
        <img class="photo" src="my edited files/event/471344866_1093007729503401_4810243279799651894_n.jpg">
        <img class="photo" src="my edited files/event/471365055_1093007722836735_6543861750192333084_n.jpg">
        <img class="photo" src="my edited files/event/DSC03502.jpg">
        <img class="photo" src="my edited files/event/DSC03509.jpg">
        <img class="photo" src="my edited files/event/DSC03678.jpg">
        <img class="photo" src="my edited files/event/DSC03762.jpg">
        <img class="photo" src="my edited files/event/DSC03967.jpg">
        <img class="photo" src="my edited files/event/DSC03985.jpg">
        <img class="photo" src="my edited files/event/DSC04026.jpg">
        <img class="photo" src=""my edited files/event/WhatsApp Image 2025-04-24 at 19.24.27_6cd2e677.jpg>
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.28_0b410463.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.28_9cedf7de.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.28_f6cad315.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.30_38609cca.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.30_75138f48.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.30_f85d8f8a.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.31_9ae68007.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.31_38a7a9fa.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.31_74d003cc.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.32_040ef923.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.33_0d581966.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.35_80be25e7.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.38_4163ab64.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.38_45984e38.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.38_cacb9834.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.39_e204ef38.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.40_3e90f2a1.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.40_c34df95e.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.42_02f5af11.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.42_b77339cb.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.43_69df9067.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.47_1bfeb887.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.48_09258f7b.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.49_6b8c95d6.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.49_272680c4.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.50_65b723fd.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.51_72f3f0f4.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.51_c0025db7.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.52_8fb88430.jpg">
        <img class="photo" src="my edited files/event/WhatsApp Image 2025-04-24 at 19.24.53_f5190096.jpg">
        <img class="photo" src="">
        <img class="photo" src="">
       

    </div>


    <div class="video-section">

        <p class="small-title">
            LIVE VIDEO
        </p>

        <h2>
            Concert Films
        </h2>

        <div class="video-grid">

            <video controls>
                <source
                    src="videos/concert/01.mp4"
                    type="video/mp4">
            </video>

            <video controls>
                <source
                    src="videos/concert/02.mp4"
                    type="video/mp4">
            </video>

        </div>

    </div>

</section>

</div>



<!-- =====================================================
     PRE-DEBUT PAGE
===================================================== -->

<div id="predebut" class="page">

<section class="gallery-page">

    <div class="gallery-header">

        <button
            class="back-button"
            onclick="showPage('home')">

            ← BACK TO PORTFOLIO

        </button>

        <p class="small-title">
            PORTRAIT PHOTOGRAPHY
        </p>

        <h1>
            PRE-DEBUT
        </h1>

        <p>
            Elegant portraits and cinematic moments
            before the big celebration.
        </p>

    </div>


    <div class="photo-grid">

        <img class="photo" src="my edited files/predebut/483067848_1183787970110827_950017658523386668_n.jpg">
        <img class="photo" src="my edited files/predebut/483099918_1183787850110839_8212573603976371074_n.jpg">
        <img class="photo" src="my edited files/predebut/483101526_1183787960110828_4805686125137498727_n.jpg">
        <img class="photo" src="my edited files/predebut/483103429_1183787666777524_1749452422884786303_n.jpg">
        <img class="photo" src="my edited files/predebut/484337360_1183787653444192_4421653807648611078_n.jpg">
        <img class="photo" src="my edited files/predebut/484363140_1183787616777529_7628772909693813123_n.jpg">
        <img class="photo" src="my edited files/predebut/484546405_1183787920110832_8062261221375714522_n.jpg">
        <img class="photo" src="my edited files/predebut/484580116_1183787776777513_3629486431915043008_n.jpg">
        <img class="photo" src="my edited files/predebut/484592893_1183787573444200_1634524583526945119_n.jpg">
        <img class="photo" src="my edited files/predebut/484798800_1183787606777530_7629327781371667293_n.jpg">

    </div>


    <div class="video-section">

        <p class="small-title">
            CINEMATIC VIDEOS
        </p>

        <h2>
            Pre-Debut Films
        </h2>

        <div class="video-grid">

            <video controls>
                <source
                    src="videos/predebut/01.mp4"
                    type="video/mp4">
            </video>

            <video controls>
                <source
                    src="videos/predebut/02.mp4"
                    type="video/mp4">
            </video>

        </div>

    </div>

</section>

</div>



<!-- =====================================================
     LIGHTBOX
===================================================== -->

<div id="lightbox" class="lightbox">

    <span
        class="close"
        onclick="closeLightbox()">
        ×
    </span>

    <button
        class="light-prev"
        onclick="previousImage()">
        ‹
    </button>

    <img id="lightboxImage">

    <button
        class="light-next"
        onclick="nextImage()">
        ›
    </button>

</div>



<!-- =====================================================
     FOOTER
===================================================== -->

<footer>

    © 2026 MHARVIN VIRTUAL STUDIO

</footer>



<script>

/* =====================================================
   PAGE NAVIGATION
===================================================== */

function showPage(pageName) {

    const pages = document.querySelectorAll(".page");

    pages.forEach(function(page) {

        page.classList.remove("active");

    });

    document
        .getElementById(pageName)
        .classList.add("active");

    window.scrollTo(0, 0);
    // If opening bookings page, render calendar
    if (pageName === 'bookings') {
        const today = new Date();
        renderCalendar(today.getFullYear(), today.getMonth());
        renderBookingsForDate(null);
    }
}


/* =====================================================
   PORTFOLIO
===================================================== */

function showGallery(category) {

    showPage(category);

}


/* =====================================================
   WEDDING SLIDESHOW AUTOPLAY
===================================================== */

function startSlideshow(selector) {

    const slides = document.querySelectorAll(selector);

    if (!slides.length) {
        return;
    }

    let currentIndex = 0;

    setInterval(function() {

        slides[currentIndex].classList.remove("active");

        currentIndex = (currentIndex + 1) % slides.length;

        slides[currentIndex].classList.add("active");

    }, 2000);

}


document.addEventListener("DOMContentLoaded", function() {
    startSlideshow(".wedding-slide");
    startSlideshow(".concert-slide");
});


/* =====================================================
   HOME PORTFOLIO SCROLL
===================================================== */

function scrollToPortfolio() {

    document
        .getElementById("portfolio")
        .scrollIntoView({
            behavior: "smooth"
        });

}


/* =====================================================
   LIGHTBOX
===================================================== */

let currentImages = [];

let currentImageIndex = 0;


/* Get all photos */

document.addEventListener("click", function(event) {

    if (event.target.classList.contains("photo")) {

        const gallery =
            event.target
            .closest(".page");

        currentImages =
            Array.from(
                gallery.querySelectorAll(".photo")
            );

        currentImageIndex =
            currentImages.indexOf(event.target);

        openLightbox();

    }

});


function openLightbox() {

    const image =
        currentImages[currentImageIndex];

    document
        .getElementById("lightboxImage")
        .src = image.src;

    document
        .getElementById("lightbox")
        .classList.add("active");

}


function closeLightbox() {

    document
        .getElementById("lightbox")
        .classList.remove("active");

}


function nextImage() {

    currentImageIndex++;

    if (
        currentImageIndex >=
        currentImages.length
    ) {

        currentImageIndex = 0;

    }

    openLightbox();

}


function previousImage() {

    currentImageIndex--;

    if (currentImageIndex < 0) {

        currentImageIndex =
            currentImages.length - 1;

    }

    openLightbox();

}


/* =====================================================
   BOOKING MODAL SCRIPTS
===================================================== */

function openBookingModal() {
    document.getElementById('bookingModal').classList.add('active');
}

function closeBookingModal() {
    document.getElementById('bookingModal').classList.remove('active');
}

function submitBooking(event) {
    event.preventDefault();

    const form = document.getElementById('bookingForm');

    const services = Array.from(form.querySelectorAll('input[name="service"]:checked')).map(i => i.value);
    const eventType = form.eventType.value || '';
    const location = form.location.value || '';
    const name = form.name.value || '';
    const date = form.date.value || '';
    const phone = form.phone.value || '';
    const details = form.details.value || '';

    if (!services.length) {
        alert('Please select at least one service (Photography or Videography).');
        return;
    }

    // Build a formal booking message
    const formalMessageParts = [];
    formalMessageParts.push(`Hello — this is ${name}.`);
    formalMessageParts.push(`I request booking for ${services.join(', ')} (event: ${eventType}).`);
    if (date) formalMessageParts.push(`Date: ${date}` + (form.time && form.time.value ? ` at ${form.time.value}` : ''));
    formalMessageParts.push(`Location: ${location}`);
    formalMessageParts.push(`Contact: ${phone}.`);
    if (details) formalMessageParts.push(`Additional info: ${details}`);

    const formalMessage = formalMessageParts.join(' ');

    const waNumber = '971559424886';
    const waUrl = 'https://wa.me/' + waNumber + '?text=' + encodeURIComponent(formalMessage);

    // Messenger link to your Facebook page (opens conversation with page)
    const fbMessenger = 'https://your-new-link.com?ref=' + encodeURIComponent(formalMessage);

    // Open both so you receive the booking on WhatsApp and Messenger (two tabs)
    // Save booking locally so you can see it on the calendar in "Bookings"
    const booking = {
        id: 'b_' + Date.now(),
        services,
        eventType,
        location,
        name,
        date,
        time: form.time && form.time.value ? form.time.value : '',
        phone,
        details,
        createdAt: new Date().toISOString()
    };

    saveBookingToStorage(booking);

    // If user is viewing bookings page, refresh calendar view
    const bookingsPage = document.getElementById('bookings');
    if (bookingsPage && bookingsPage.classList.contains('active')) {
        const today = new Date();
        renderCalendar(calendarYear || today.getFullYear(), (calendarMonth != null) ? calendarMonth : today.getMonth());
        if (selectedDateStr) renderBookingsForDate(selectedDateStr);
    }

    window.open(waUrl, '_blank');
    window.open(fbMessenger, '_blank');

    const successEl = document.getElementById('bookingSuccessMessage');
    if (successEl) {
        successEl.style.display = 'block';
    }

    setTimeout(() => {
        closeBookingModal();
        if (successEl) {
            successEl.style.display = 'none';
        }
    }, 2200);
}

/* =====================================================
   BOOKINGS STORAGE AND CALENDAR RENDER
===================================================== */

function saveBookingToStorage(booking) {
    const bookings = loadBookingsFromStorage();
    bookings.push(booking);
    localStorage.setItem('mharvin_bookings', JSON.stringify(bookings));
}

function loadBookingsFromStorage() {
    try {
        const raw = localStorage.getItem('mharvin_bookings');
        if (!raw) return [];
        return JSON.parse(raw);
    } catch (e) {
        return [];
    }
}

let calendarYear = null;
let calendarMonth = null; // 0-based
let selectedDateStr = null; // YYYY-MM-DD

function renderCalendar(year, month) {
    calendarYear = year;
    calendarMonth = month;

    const monthLabel = document.getElementById('monthLabel');
    const dt = new Date(year, month, 1);
    const monthName = dt.toLocaleString(undefined, { month: 'long' });
    monthLabel.textContent = monthName + ' ' + year;

    const grid = document.getElementById('calendarGrid');
    grid.innerHTML = '';

    const dayNames = ['Sun','Mon','Tue','Wed','Thu','Fri','Sat'];
    dayNames.forEach(d => {
        const el = document.createElement('div');
        el.className = 'cell';
        el.style.fontWeight = '700';
        el.style.textAlign = 'center';
        el.textContent = d;
        grid.appendChild(el);
    });

    const firstDay = new Date(year, month, 1).getDay();
    const daysInMonth = new Date(year, month+1, 0).getDate();

    // empty cells
    for (let i=0;i<firstDay;i++) {
        const el = document.createElement('div');
        el.className = 'cell';
        el.style.background='transparent';
        grid.appendChild(el);
    }

    const bookings = loadBookingsFromStorage();

    for (let d=1; d<=daysInMonth; d++) {
        const dateKey = formatDateKey(year, month+1, d);
        const dayCell = document.createElement('div');
        dayCell.className = 'cell';
        dayCell.dataset.date = dateKey;
        dayCell.innerHTML = '<div style="font-weight:700">'+d+'</div>';

        const has = bookings.some(b => b.date === dateKey);
        if (has) {
            dayCell.classList.add('booked');
            const dot = document.createElement('div');
            dot.className = 'dot';
            dayCell.appendChild(dot);
        }

        dayCell.addEventListener('click', function() {
            selectedDateStr = this.dataset.date;
            renderBookingsForDate(selectedDateStr);
        });

        grid.appendChild(dayCell);
    }

    // prev/next handlers
    document.getElementById('prevMonth').onclick = function(){
        const m = calendarMonth - 1;
        const y = m < 0 ? calendarYear - 1 : calendarYear;
        renderCalendar(y, (m+12)%12);
    };
    document.getElementById('nextMonth').onclick = function(){
        const m = calendarMonth + 1;
        const y = m > 11 ? calendarYear + 1 : calendarYear;
        renderCalendar(y, m%12);
    };
}

function renderBookingsForDate(dateStr) {
    const listRoot = document.getElementById('bookingsForDate');
    const label = document.getElementById('selectedDateLabel');
    listRoot.innerHTML = '';

    const bookings = loadBookingsFromStorage();

    if (!dateStr) {
        label.textContent = 'Select a date';
        listRoot.innerHTML = '<p style="color:#999">Click any date on the calendar to view bookings for that day.</p>';
        return;
    }

    label.textContent = formatDateDisplay(dateStr);

    const dayBookings = bookings.filter(b => b.date === dateStr);

    if (!dayBookings.length) {
        listRoot.innerHTML = '<p style="color:#999">No bookings for this date.</p>';
        return;
    }

    dayBookings.forEach(b => {
        const item = document.createElement('div');
        item.className = 'booking-item';
        item.innerHTML = `
            <div style="font-weight:700">${b.name} — ${b.services.join(', ')}</div>
            <div style="color:#bbb; font-size:13px">Event: ${b.eventType} • Time: ${b.time || '—'}</div>
            <div style="color:#999; margin-top:6px">Contact: ${b.phone}</div>
            <div style="color:#ccc; margin-top:8px">${b.details || ''}</div>
        `;
        listRoot.appendChild(item);
    });
}

function formatDateKey(y, m, d) {
    // y - full year, m - month number 1-12, d - day
    const mm = String(m).padStart(2,'0');
    const dd = String(d).padStart(2,'0');
    return `${y}-${mm}-${dd}`;
}

function formatDateDisplay(dateStr) {
    const t = new Date(dateStr + 'T00:00:00');
    return t.toLocaleDateString(undefined, { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' });
}



/* =====================================================
   KEYBOARD CONTROLS
===================================================== */

document.addEventListener(
    "keydown",
    function(event) {

        if (event.key === "Escape") {

            closeLightbox();

        }

        if (event.key === "ArrowRight") {

            nextImage();

        }

        if (event.key === "ArrowLeft") {

            previousImage();

        }

    }
);

</script>


</body>
</html>

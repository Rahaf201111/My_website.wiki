
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ديوان الشعر العربي</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

    <header>
        <h1>ديوان الشعر العربي</h1>
        <nav>
            <a href="#">الرئيسية</a>
            <a href="#">قصيدة عشوائية</a>
            <a href="#">عن الموقع</a>
        </nav>
    </header>

    <main>
        <section id="poem">
            <h2>قصيدة اليوم</h2>
            <p>"إذا غامرتَ في شرفٍ مرُومِ ** فلا تقنعْ بما دونَ النّجومِ"</p>
            <p>- المتنبي</p>
        </section>

        <button onclick="showRandomPoem()">أعطني قصيدة عشوائية</button>
    </main>

    <script src="script.js"></script>

</body>
</html>

body {
    font-family: 'Arial', sans-serif;
    text-align: center;
    background-color: #f5f5f5;
    margin: 0;
    padding: 0;
}

header {
    background-color: #005F73;
    color: white;
    padding: 15px 0;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 15px;
    font-size: 18px;
}

main {
    margin: 20px;
    padding: 20px;
    background-color: white;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

button {
    background-color: #0A9396;
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background-color: #007f8a;
}

const poems = [
    { verse: "إذا غامرتَ في شرفٍ مرُومِ ** فلا تقنعْ بما دونَ النّجومِ", poet: "المتنبي" },
    { verse: "أَلاَ لَيْتَ الشَّبَابَ يَعُودُ يَوْمًا ** فَأُخْبِرَهُ بِمَا فَعَلَ الْمَشِيبُ", poet: "أبو العتاهية" },
    { verse: "قُم للمعلّمِ وَفِّهِ التبجيلا ** كادَ المعلّمُ أن يكونَ رسولًا", poet: "أحمد شوقي" }
];

function showRandomPoem() {
    let randomIndex = Math.floor(Math.random() * poems.length);
    let poemSection = document.getElementById("poem");

    poemSection.innerHTML = `
        <h2>قصيدة اليوم</h2>
        <p>"${poems[randomIndex].verse}"</p>
        <p>- ${poems[randomIndex].poet}</p>
    `;
}
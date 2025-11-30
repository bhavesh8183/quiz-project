<!DOCTYPE html>
<html>
<head>
    <title>HTML Quiz</title>
    <style>
        body {
            margin: 0;
            font-family: "Poppins", Arial, sans-serif;
            background: linear-gradient(135deg, #6c65a7, #c6bdcf);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        .center-page {
            width: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        .box {
            width: 80%;
            max-width: 900px; /* BIGGER CONTAINER */
            background: rgb(255, 255, 255);
            color: rgb(0, 0, 0);
            padding: 45px;
            border-radius: 18px;
            box-shadow: 0px 0px 30px rgba(255,255,255,0.35);
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.97); }
            to { opacity: 1; transform: scale(1); }
        }
        h1, h2 {
            text-align: center;
        }
        .btn {
            padding: 14px 25px;
            background: linear-gradient(135deg, #6a5af9, #8870ff);
            border: none;
            color: white;
            border-radius: 10px;
            cursor: pointer;
            margin: 10px;
            font-size: 18px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            transition: 0.2s;
        }
        .btn:hover {
            transform: scale(1.05);
        }
        .option {
            padding: 14px;
            background: #f2f2f2;
            margin: 12px 0;
            border-radius: 10px;
            cursor: pointer;
            border: 2px solid transparent;
            font-size: 17px;
        }
        .option:hover {
            background: #e7e7e7;
        }
        .selected {
            border-color: #7b61ff;
            background: #e7ddff;
        }
        .score {
            text-align: center;
            font-size: 32px;
            font-weight: bold;
        }

    </style>
</head>
<body>
<div class="center-page" id="startPage">
    <div class="box">
        <h1 style="font-size:45px; color:#5a45ff;">HTML Quiz </h1>
        <p style="text-align:center; font-size:20px;">
            15 Questions.<br>
            All Question are Compulsory.

        </p>

        <div style="text-align:center; margin-top:25px;">
            <button class="btn" onclick="startQuiz()">Start Quiz</button>
        </div>
    </div>
</div>
<div class="center-page" id="quizPage" style="display:none;">
    <div class="box">
        <h2>Question <span id="qNumber">1</span> / 15</h2>
        <h3 id="qText"></h3>

        <div id="optionsHere"></div>

        <div style="text-align:center;">
            <button class="btn" onclick="prevQuestion()">Previous</button>
            <button class="btn" onclick="nextQuestion()">Next</button>
        </div>

        <div style="text-align:center; margin-top:20px;">
            <button class="btn" onclick="submitQuiz()">Submit Quiz</button>
        </div>
    </div>
</div>
<div class="center-page" id="resultPage" style="display:none;">
    <div class="box">
        <h1>Quiz Completed </h1>
        <h2>thanku for Attempting</h2>
        <p class="score" id="score"></p>

        <div style="text-align:center;">
            <button class="btn" onclick="restart()">Try Again</button>
        </div>
    </div>
</div>

<script>
    const allQuestions = [
        { q: "What does HTML stand for?", opt: ["Hyper Text Markup Language", "High Tool Machine Language", "Hyperlinks Tool Marking Language", "None"], ans: 0 },
        { q: "Which tag creates a paragraph?", opt: ["p", "para", "pg", "text"], ans: 0 },
        { q: "Choose the correct opening tag.", opt: ["</html>", "<html>", "</head>", "<body/>"], ans: 1 },
        { q: "Which tag inserts an image?", opt: ["img", "image", "src", "pic"], ans: 0 },
        { q: "Which attribute is used for image link?", opt: ["href", "link", "src", "ref"], ans: 2 },
        { q: "Which tag is used for a line break?", opt: ["break", "lb", "br", "line"], ans: 2 },
        { q: "HTML files are saved with?", opt: [".html", ".htl", ".web", ".xml"], ans: 0 },
        { q: "Full form of CSS?", opt: ["Creative Style System", "Cascading Style Sheets", "Color Style Syntax", "Coding Sheet System"], ans: 1 },
        { q: "Which makes text bold?", opt: ["b", "i", "u", "p"], ans: 0 },
        { q: "Which makes text italic?", opt: ["i", "it", "em", "mark"], ans: 0 },

        { q: "Which creates a list?", opt: ["ul", "u", "list", "mark"], ans: 0 },
        { q: "Which links a CSS file?", opt: ["link", "css", "style", "import"], ans: 0 },
        { q: "Which is a self-closing tag?", opt: ["p", "html", "img", "body"], ans: 2 },
        { q: "Add a hyperlink using?", opt: ["a", "link", "ref", "url"], ans: 0 },
        { q: "Which is NOT an HTML heading?", opt: ["h1", "h6", "h7", "h3"], ans: 2 },
        { q: "Which creates a checkbox?", opt: ["input type='box'", "check", "input type='checkbox'", "cb"], ans: 2 },
        { q: "HTML is a ______ language.", opt: ["Programming", "Scripting", "Markup", "Machine"], ans: 2 },
        { q: "Which tag creates a table?", opt: ["table", "tab", "tbl", "t"], ans: 0 },
        { q: "Which color format is valid?", opt: ["color=blue", "color:#fff", "blue()", "style:blue"], ans: 1 },
        { q: "Which shows big text?", opt: ["big", "large", "bigger", "xl"], ans: 0 },

        { q: "Which tag creates a form?", opt: ["form", "input", "fill", "box"], ans: 0 },
        { q: "Which gives placeholder text?", opt: ["hint", "watermark", "placeholder", "text"], ans: 2 },
        { q: "HTML comments use?", opt: ["//", "/* */", "<!-- -->", "#"], ans: 2 },
        { q: "Which defines a division?", opt: ["div", "dv", "divide", "section"], ans: 0 },
        { q: "Which plays a video?", opt: ["movie", "media", "video", "mp4"], ans: 2 },
        { q: "Which makes ordered list?", opt: ["ul", "ol", "list", "order"], ans: 1 },
        { q: "Which adds input field?", opt: ["input", "box", "enter", "field"], ans: 0 },
        { q: "Root tag?", opt: ["start", "html", "body", "page"], ans: 1 },
        { q: "Tooltip uses?", opt: ["title", "hover", "tip", "alt"], ans: 0 },
        { q: "Button tag?", opt: ["btn", "button", "click", "press"], ans: 1 },
        { q: "Open link in new tab?", opt: ["new", "_blank", "tab", "open"], ans: 1 },
        { q: "Which inserts audio?", opt: ["audio", "sound", "music", "mp3"], ans: 0 },
        { q: "Dropdown?", opt: ["drop", "select", "choose", "pick"], ans: 1 },
        { q: "Label tag?", opt: ["tag", "label", "lb", "text"], ans: 1 },
        { q: "Inline CSS uses?", opt: ["style", "css", "inline", "font"], ans: 0 },
        { q: "Code text tag?", opt: ["code", "pre", "text", "dev"], ans: 0 },
    ];

    const questions = allQuestions.sort(() => Math.random() - 0.5).slice(0, 15);

    let index = 0;
    let answers = {};
    function startQuiz() {
        document.getElementById("startPage").style.display = "none";
        document.getElementById("quizPage").style.display = "flex";
        loadQuestion();
    }

    function loadQuestion() {
        let q = questions[index];

        document.getElementById("qNumber").innerText = index + 1;
        document.getElementById("qText").innerText = q.q;

        let optBox = document.getElementById("optionsHere");
        optBox.innerHTML = "";

        q.opt.forEach((text, i) => {
            let div = document.createElement("div");
            div.className = "option";
            div.innerText = text;

            if (answers[index] === i) div.classList.add("selected");

            div.onclick = () => {
                answers[index] = i;
                loadQuestion();
            };

            optBox.appendChild(div);
        });
    }

    function nextQuestion() {
        if (index < 14) {
            index++;
            loadQuestion();
        }
    }

    function prevQuestion() {
        if (index > 0) {
            index--;
            loadQuestion();
        }
    }

    function submitQuiz() {
        let score = 0;
        questions.forEach((q, i) => {
            if (answers[i] === q.ans) score++;
        });

        document.getElementById("quizPage").style.display = "none";
        document.getElementById("resultPage").style.display = "flex";
        document.getElementById("score").innerText = "Your Score: " + score + " / 15";
    }

    function restart() {
        window.location.reload();
    }
</script>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Imran Hussain - Portfolio</title>

    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            background: #0b0f19;
            color: white;
        }

        /* NAVBAR */
        nav {
            width: 100%;
            padding: 20px 60px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(0,0,0,0.4);
            position: fixed;
            top: 0;
            left: 0;
            backdrop-filter: blur(6px);
            z-index: 100;
        }

        nav .logo {
            font-size: 30px;
            font-weight: bold;
            color: #4da8ff;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 30px;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-size: 16px;
        }

        .btn-talk {
            padding: 10px 20px;
            background: #217CFF;
            color: white;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
        }

        /* SECTIONS */
        section {
            width: 80%;
            margin: auto;
            padding-top: 120px;
        }

        h1 span {
            color: #4da8ff;
        }

        h2 {
            color: #4da8ff;
        }

        .intro {
            display: flex;
            align-items: center;
            gap: 40px;
            margin-top: 40px;
        }

        .intro img {
            width: 220px;
            height: 260px;
            object-fit: cover;
            border-radius: 12px;
            border: 3px solid #4da8ff;
        }

        .card {
            border: 1px solid #2d3748;
            padding: 20px;
            border-radius: 10px;
            background: #111827;
            margin-bottom: 20px;
        }

        footer {
            text-align: center;
            padding: 30px;
            margin-top: 50px;
            background: #0d1320;
        }

        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
        }

        .skill-box {
            background: #1a2234;
            padding: 10px 20px;
            border-radius: 8px;
        }
    </style>
</head>
<body>

    <!-- NAVBAR -->
    <nav>
        <div class="logo">IH[IMRAN HUSSAIN]</div>
        <ul>
            <li><a href="#about">About</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#education">Education</a></li>
            <li><a href="#experience">Experience</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
        <a class="btn-talk" href="mailto:imran734.hussain@gmail.com">Let's Talk</a>
    </nav>

    <!-- ABOUT -->
    <section id="about">
        <h1>About <span>Me</span></h1>

        <div class="intro">



            <p class="card" style="flex: 1;">
                A highly self-motivated and curious learner with a strong passion for technology, data, and problem-solving. I enjoy engaging with people, exploring innovative ideas, and taking initiative to deliver meaningful results. Currently pursuing my MS in Data Science from Christ University, where I am building expertise in Machine Learning, Analytics, Python, and Statistical Modeling. I also have hands-on industry exposure through my role at Tech Mahindra as an Associate Software Developer, where I work on real-world technical challenges, collaborate with teams, and contribute to impactful solutions. My goal is to combine data-driven decision-making with software development to build intelligent and scalable systems.
                <b>MS in Data Science from Christ University</b> and aiming to build
                a strong career in technology and analytics.
            </p>
        </div>
    </section>

    <!-- SKILLS -->
    <section id="skills">
        <h1>My <span>Skills</span></h1>

        <div class="card skills">
            <div class="skill-box">Python</div>
            <div class="skill-box">Machine Learning</div>
            <div class="skill-box">Data Analysis</div>
            <div class="skill-box">Statistics</div>
            <div class="skill-box">SQL</div>
            <div class="skill-box">Excel</div>
            <div class="skill-box">Basic Programming</div>
            <div class="skill-box">Communication</div>
        </div>
    </section>

    <!-- EDUCATION -->
    <section id="education">
        <h1>Education</h1>

        <div class="card">
            <h2>Persuing MS in Data Science </h2>
            <p><b>University:</b> Christ University Lavasa campus</p>
            <p>
                Learning Machine Learning, Data Analytics, Python, Statistics,
                and real-world data projects.
            </p>
        </div>

        <div class="card">
            <h2>BCA graduated 2024</h2>
            <p>Guru Gobind Singh Indraprastha University (Awadh Centre Of Education)</p>
        </div>

        <div class="card">
            <h2>12th — Commerce with IP</h2>
            <p>Dr. Radhakrishnan International School (CBSE - 2021)</p>
        </div>
    </section>

    <!-- EXPERIENCE -->
    <section id="experience">
        <h1>Work <span>Experience</span></h1>

        <div class="card">
            <h2>Tech Mahindra</h2>
            <p><b>Role:</b> software developer associate  intern </p>
            <p><b>Status:</b> Completed</p>
            <p>
                Worked on frontend websites, documentation with  crm sheet, teamwork, data handling,
                communication, and real corporate environment experience.
                Improved technical and professional skills.
            </p>
        </div>

        <div class="card">
            <h2>Academic Projects – Data Science</h2>
            <p>Developing ML models, performing data analytics, and working on Python-based DS projects.</p>
        </div>
    </section>

    <!-- CONTACT -->
    <section id="contact">
        <h1>Contact <span>Me</span></h1>

        <div class="card">
            <p><b>Phone:</b> +91 87974 15684</p>
            <p><b>Email:</b> imran734.hussain@gmail.com</p>
            <p><b>LinkedIn:</b> linkedin.com/in/imran-hussain-87346h3423</p>
        </div>
    </section>

    <footer>© 2025 Imran Hussain. All rights reserved.</footer>
<!-- Code injected by live-server -->
<script>
	// <![CDATA[  <-- For SVG support
	if ('WebSocket' in window) {
		(function () {
			function refreshCSS() {
				var sheets = [].slice.call(document.getElementsByTagName("link"));
				var head = document.getElementsByTagName("head")[0];
				for (var i = 0; i < sheets.length; ++i) {
					var elem = sheets[i];
					var parent = elem.parentElement || head;
					parent.removeChild(elem);
					var rel = elem.rel;
					if (elem.href && typeof rel != "string" || rel.length == 0 || rel.toLowerCase() == "stylesheet") {
						var url = elem.href.replace(/(&|\?)_cacheOverride=\d+/, '');
						elem.href = url + (url.indexOf('?') >= 0 ? '&' : '?') + '_cacheOverride=' + (new Date().valueOf());
					}
					parent.appendChild(elem);
				}
			}
			var protocol = window.location.protocol === 'http:' ? 'ws://' : 'wss://';
			var address = protocol + window.location.host + window.location.pathname + '/ws';
			var socket = new WebSocket(address);
			socket.onmessage = function (msg) {
				if (msg.data == 'reload') window.location.reload();
				else if (msg.data == 'refreshcss') refreshCSS();
			};
			if (sessionStorage && !sessionStorage.getItem('IsThisFirstTime_Log_From_LiveServer')) {
				console.log('Live reload enabled.');
				sessionStorage.setItem('IsThisFirstTime_Log_From_LiveServer', true);
			}
		})();
	}
	else {
		console.error('Upgrade your browser. This Browser is NOT supported WebSocket for Live-Reloading.');
	}
	// ]]>
</script>
</body>
</html>

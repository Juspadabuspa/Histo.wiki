📊 HISTO – Premier League ELO Tracker
HISTO is a Premier League analytics dashboard that tracks team performance using a dynamic ELO rating system. It blends historical match data, statistical modeling, and interactive visualizations to tell the story of how each club has risen or fallen over time.

🔧 What Does HISTO Do?
HISTO calculates and visualizes the ELO rating of each Premier League club across multiple seasons. It adjusts ratings dynamically based on:

Match outcome (win/draw/loss)

Goal difference

Late-season weighting

Away win bonuses

Derby match multipliers

Inactivity decay

The result: a highly responsive and fair ranking system that reflects momentum and rivalry just like in chess or FIFA ratings.

🖥️ Key Features
✅ Team Analysis
View a team’s ELO progression across selected seasons

Compare multiple seasons visually

Modified timeline graph with clean, responsive design

✅ Season Overview
Bubble chart visualization for a full-season snapshot

Each bubble reflects rank, ELO, and interactivity

Toggle between chart, table, or both

✅ Club Dashboard
Performance breakdown vs. higher/lower ELO opponents

Flip cards for “Best” and “Worst” opponents

Dynamic video/logo front and stat-backed back

Full-page background changes to the selected club's branding

✅ Aesthetic Enhancements
Custom phthalo-green themed gradients

Live animated “HISTO” header logo

Loader animation and hover effects

Consistent font, shadows, and layout polish

📂 Folder Structure
bash
Copy
📁 Assets
   ├── team_logos/           # PNG logos for each team
   └── team_backgrounds/     # PNG backgrounds used for full-page themes

📄 main.py                   # Main [Streamlit](https://streamlit.io/) app file
📄 requirements.txt          # Python dependencies
📈 Built With
Streamlit

Pandas

Plotly

[MySQL Connector](https://pypi.org/project/mysql-connector-python/)

[Custom CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) for UI polish

🚀 Getting Started
To run the app locally:

bash
Copy
git clone https://github.com/your-username/histo-elo-tracker.git
cd histo-elo-tracker
pip install -r requirements.txt
streamlit run main.py
✍️ Contributing
Pull requests are welcome! Please open an issue first to discuss major changes.
Let’s make ELO tracking beautiful, fast, and insightful.
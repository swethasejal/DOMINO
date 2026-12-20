DOMINO – The City Failure Simulator
When One System Fails, What Happens Next?

An interactive infrastructure dependency analyzer for DECODEP HACKDAY 2.0, problem statement DIS04 – Smart Disaster Infrastructure Dependency Analyzer.

DOMINO models a fictional smart city (15 nodes across electricity, water, transportation, healthcare, communication, emergency services and operations). Break one node and watch the failure cascade through the dependency graph, see why each node changed, restore nodes, and compare scenarios and repair orders.

All data is fictional. DOMINO does not predict real disasters and gives no emergency instructions.

Quick start
cd DOMINO
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
Open http://127.0.0.1:5000 (landing page) or http://127.0.0.1:5000/dashboard.

Cytoscape.js and Chart.js are bundled in static/vendor/, so the dashboard works offline. Only the Google Fonts link needs internet; it falls back to system fonts.

The SQLite database (database/domino.db) is created and seeded automatically on first run.

Run the tests
python -m pytest -q
31 tests cover node loading, dependency correctness, propagation, unconnected nodes, recovery with unresolved dependencies, multiple failures, reset, dashboard-vs-simulation consistency, loop safety (the city contains a real cycle between the Communication Tower and Network Centre), and API error handling.

5–7 minute demo script
Open /dashboard. Point out the KPI strip and the map (shape = category, border colour = status).
Click Play The Domino Event. It resets, fails the Main Power Station, animates the cascade round by round, shows critical nodes (risk heat on the map), restores the station and shows recovery.
Click any node, read the Node tab explanation, then Simulate outage on a second node to show multiple failures.
What if…? tab: tick scenarios and Compare. Then run Multiple infrastructure failures on the map.
Recovery tab: restore one node and show that dependants waiting on another failed node stay impacted. Click Compare repair orders.
Analytics and Timeline tabs: live charts, replay a past event, Download report.
Tips: Reset clears failures and history. Shift+Reset reloads the default fictional city data. Untick Animate cascade for instant results.

How the simulation works
Each link provider → dependent has a weight: the share of the dependent's service that comes from that provider. Weight not claimed by providers is the node's own capacity (backup, stock, manual operation).
Provider factor: operational 1.0, degraded 0.5, failed or disrupted 0.
service level = own capacity + Σ weight × provider factor
100% → operational. Below 100% but at or above the node's threshold → degraded. Below threshold → disrupted. Failed by the user → failed.
Rounds are synchronous and service levels can only fall during a run, so it always settles. A hard round cap also guards against bad data, so cycles cannot loop forever.
Recovery recomputes from the remaining directly failed nodes, so a restored node only revives services whose other dependencies are also back.
Critical nodes use NetworkX degree centrality, betweenness centrality, downstream dependency count and single-failure cascade size, combined into a score. These describe this fictional graph, not real-world criticality.
Explanations come from a rule-based engine over real simulation output. It is not a trained AI model.
REST API
Method	Endpoint	Purpose
GET	/api/nodes	Nodes with live status, metrics, dependencies
GET	/api/dependencies	Directed links with weights
GET	/api/dashboard	KPIs, categories, explanation, recovery progress
POST	/api/simulate-failure	{node_id}, {node_ids} or {scenario_id}
POST	/api/restore-node	{node_id}
POST	/api/restore-all	Restore every failed node
POST	/api/reset	{} reset state; {"mode":"full"} reload defaults; {"keep_history":true}
GET	/api/scenarios	Preset scenarios with preview numbers
POST	/api/scenarios/compare	{scenario_ids:[…]} dry-run comparison
GET	/api/critical-nodes	Ranked graph metrics and explanations
GET	/api/simulation-history	Failure and recovery events with replay data
GET	/api/explain/<node_id>	Rule-based node explanation
POST	/api/recovery-compare	Compare repair orders for current failures
GET	/api/report	Downloadable Markdown report
Errors return {"ok": false, "error": {"code", "message"}} with a matching HTTP status.

Project layout
DOMINO/
├── app.py  database.py  simulation_engine.py  graph_analysis.py  explanation_engine.py
├── requirements.txt  README.md
├── database/            SQLite file created on first run
├── templates/           index.html, dashboard.html
├── static/css/style.css
├── static/js/           dashboard.js, simulation.js, charts.js
├── static/vendor/       Cytoscape.js, Chart.js (MIT)
├── tests/               test_simulation.py, test_api.py
└── docs/                Presentation outline and Swetha_SV_DOMINO.pptx
Limitations
Fictional weights and thresholds, a simple additive service model, one repair crew in the repair-order comparison, and no real-time data.

Author
Swetha SV, first-year MTech Integrated Data Science, VIT. Built for DECODEP HACKDAY 2.0 (DIS04). Licensed under MIT.

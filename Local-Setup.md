
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Local Setup</h1><p>This page explains how to run WatchTower locally for development.</p><h2>Prerequisites</h2><p>Before starting, make sure you have:</p><ul><li><p>Node.js installed</p></li><li><p>npm installed</p></li><li><p>Access to the project’s environment variables</p></li><li><p>A PostgreSQL-compatible database connection string for the current <code inline="">main</code> branch</p></li></ul><p>WatchTower uses a Node/Express backend, a static frontend served by the backend, and a PostgreSQL database through Drizzle ORM.</p><h2>1. Clone the Repository</h2><pre><code class="language-bash">git clone https://github.com/cse110-sp26-group08/WatchTower.git
cd WatchTower
</code></pre><h2>2. Install Dependencies</h2><p>From the root <code inline="">WatchTower/</code> directory, install the backend dependencies:</p><pre><code class="language-bash">npm install --prefix backend
</code></pre><p>This installs the packages needed by the Express backend.</p><h2>3. Add Environment Files</h2><p>Create the following two files inside the <code inline="">backend/</code> directory:</p><pre><code class="language-text">WatchTower/
└── backend/
    ├── .env
    └── .env.test
</code></pre><p>Both files should use this general structure:</p><pre><code class="language-env">DATABASE_URL=&lt;your-postgres-connection-string&gt;
PORT=3000
SESSION_SECRET=&lt;your-session-secret&gt;
</code></pre><h3>Environment Variable Notes</h3>
Variable | Purpose
-- | --
DATABASE_URL | Connection string for the PostgreSQL database
PORT | Local port for the Express server
SESSION_SECRET | Secret used by Express sessions

<p>Some routes require an active login session.</p><h2>9. Troubleshooting</h2><h3><code inline="">DATABASE_URL</code> Error</h3><p>If the app cannot connect to the database, check that:</p><ul><li><p><code inline="">backend/.env</code> exists</p></li><li><p><code inline="">DATABASE_URL</code> is filled in</p></li><li><p>The database URL is valid</p></li><li><p>The database service is running and reachable</p></li></ul><h3>Port Already in Use</h3><p>If port <code inline="">3000</code> is already being used, change the port in <code inline="">backend/.env</code>:</p><pre><code class="language-env">PORT=3001
</code></pre><p>Then open:</p><pre><code class="language-text">http://localhost:3001
</code></pre><h3>Missing Tables or Schema Errors</h3><p>Run the backend start command so migrations are applied:</p><pre><code class="language-bash">npm --prefix backend start
</code></pre><h3>Login or Session Issues</h3><p>If login does not persist, check that <code inline="">SESSION_SECRET</code> is set in <code inline="">backend/.env</code>.</p><p>For local development, the backend has a fallback session secret, but using an explicit value is better.</p><h3>Dependency Issues</h3><p>If packages seem outdated or missing, reinstall backend dependencies:</p><pre><code class="language-bash">rm -rf backend/node_modules
npm install --prefix backend
</code></pre><p>On Windows PowerShell, use:</p><pre><code class="language-powershell">Remove-Item -Recurse -Force backend/node_modules
npm install --prefix backend
</code></pre><h2>10. Notes for Older Branches</h2><p>The current <code inline="">main</code> branch uses PostgreSQL with Drizzle ORM.</p><p>Some older branches may use MongoDB instead. For those branches, the environment file may use:</p><pre><code class="language-env">MONGODB_URI=&lt;your-mongodb-connection-string&gt;
PORT=3000
</code></pre><p>Check the branch README or ask the team before switching database setups.</p><h2>11. Quick Setup Checklist</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Clone the repo</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Run <code inline="">npm install --prefix backend</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Add <code inline="">backend/.env</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Add <code inline="">backend/.env.test</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Confirm <code inline="">DATABASE_URL</code> is set</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Run <code inline="">npm start</code> or <code inline="">npm --prefix backend start</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Open <code inline="">http://localhost:3000</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Create an account</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Register a test app</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Confirm dashboard loads successfully</p></li></ul></body></html><!--EndFragment-->
</body>
</html>
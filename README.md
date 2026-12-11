# ☕ Project Manager: Java Swing + REST API + Web UI

A small project-management CRUD written in Java. One Maven project starts a **REST API** (Javalin), a **desktop app** (Java Swing) and serves a **web page** (Bootstrap + vanilla JavaScript), all working on the same CSV file.

![Web interface](docs/screenshots/web-ui.png)

![Desktop interface (Java Swing)](docs/screenshots/desktop-swing.png)

> The app interface is in Portuguese (the original language of the project).

---

## ✨ Features

- Create, list, edit and delete projects (name, description, category and status).
- **REST API** with `GET`, `POST`, `PUT` and `DELETE`, JSON in and out, and validation of the required name (`400` with an error message).
- **Web UI** talking to the API with `fetch`. Two versions are served: `index.html` (classic) and `indexNovo.html` (newer layout, shown above).
- **Desktop UI** in Swing with a form, a `JTable` and buttons to register, change, delete, clear and reload.
- Automatic ID generation and CSV persistence (`src/dao/projetos.csv`, with 50 sample projects).
- Layered code: `model` → `dao` → `service` → `api` / `view`.

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| API server | [Javalin](https://javalin.io/) 7 |
| JSON | Jackson |
| Desktop | Java Swing |
| Web | HTML5, Bootstrap 5.3, JavaScript |
| Build | Maven |
| Storage | CSV file |

## 🚀 Running it

**Requirements:** JDK 21 and Maven 3.9+. Run the commands from the project root (the CSV and the web files use relative paths). A graphical desktop is needed for the Swing window.

```bash
git clone https://github.com/kaiquecerri/java-desktop
cd java-desktop
mvn compile exec:java -Dexec.mainClass=Main
```

On Linux/macOS you can also run `./start.sh`, which runs the same two Maven commands.

`Main` starts the API on port **7070** and opens the Swing window. Then open the web UI in your browser:

- http://localhost:7070/index.html
- http://localhost:7070/indexNovo.html

To run only the API (no desktop window): `mvn compile exec:java -Dexec.mainClass=api.Api`.

## 🔌 API

Base URL: `http://localhost:7070`

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/projetos` | List all projects |
| `GET` | `/api/projeto/{id}` | Get one project (`404` if missing) |
| `POST` | `/api/projeto` | Create a project (`201`; `400` if `nome` is empty) |
| `PUT` | `/api/projeto/{id}` | Update a project |
| `DELETE` | `/api/projeto/{id}` | Delete a project (`204`; `404` if missing) |
| `GET` | `/api/categorias` | List of categories |
| `GET` | `/api/status` | List of statuses |

Example:

```bash
curl -X POST http://localhost:7070/api/projeto \
  -H "Content-Type: application/json" \
  -d '{"nome":"Portfolio","descricao":"Personal site","categoria":"Web","status":"Em desenvolvimento"}'
```

A project looks like this:

```json
{ "id": 51, "nome": "Portfolio", "descricao": "Personal site", "categoria": "Web", "status": "Em desenvolvimento" }
```

## 📁 Structure

```text
src/
├── Main.java            # starts the API + the desktop window
├── api/Api.java         # Javalin routes
├── model/Projeto.java   # project entity
├── dao/                 # CSV persistence + sample data
├── service/             # business rules (shared by API and Swing)
├── util/ErroResponse.java
├── view/                # Swing screens and terminal menu
└── public/              # web UI (HTML + JS)
```

## ⚠️ Known limitations

- The Swing app uses the service layer and the CSV directly; it does **not** call the REST API. Only the web UI does.
- Data is stored as `;`-separated text, so a `;` inside a name or description is not escaped and breaks that line.
- `GET`/`PUT` with a non-numeric id, or a `PUT` without `nome`/`descricao`, returns a `500` instead of a `400`.
- `/api/categorias` lists Web/Software/Mobile/Outros, while the screens use Web/Mobile/Desktop/Outro.
- On Windows, the table header of the Swing screen renders white on white.
- Learning project: no authentication, no tests, and a CSV file instead of a database.

## 👤 Author

**Kaique Cerri**: [GitHub](https://github.com/kaiquecerri) · [Portfolio](https://kaiquecerri.github.io/portfolio/)

# LeadFlow CRM

**Replace scattered spreadsheets with one workspace for leads, contacts, deals, and follow-ups.**

[![Open the live app](https://img.shields.io/badge/Open_the_live_app-2563EB?style=for-the-badge)](https://crm.ajitonix.com/) [![API reference](https://img.shields.io/badge/API_reference-334155?style=for-the-badge)](./API_ENDPOINTS.md) [![MIT License](https://img.shields.io/badge/License-MIT-15803D?style=for-the-badge)](./LICENSE)

The live workspace requires sign-in. If you’re exploring, start with sample data rather than real customer information.

## ✨ What you can do

| Workflow | What LeadFlow supports |
| --- | --- |
| **Manage leads** | Create, search, and update leads; track their status and add custom fields. |
| **Move spreadsheet data** | Import CSV and Excel files and export leads for use outside the CRM. |
| **Organize contacts and deals** | Link contacts to leads and track opportunities through deal stages. |
| **Stay on top of follow-ups** | Schedule follow-ups, see them in the calendar, and mark them complete. |
| **Collaborate in a workspace** | Invite teammates and manage workspace membership. |

**Try this:** Add a sample lead → schedule a follow-up → link a deal and move it to the next stage.

## 🧰 Tech stack

![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0891B2?style=flat-square&logo=tailwindcss&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-30363D?style=flat-square&logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-157F55?style=flat-square&logo=mongodb&logoColor=white)

```mermaid
flowchart LR
    Client["React + Vite UI"] -->|"REST requests"| API["Node.js + Express API"]
    API -->|"Mongoose"| Database[("MongoDB")]
```

## ⚙️ Run locally

You’ll need **Node.js 22.13+**, npm, and a MongoDB instance. Run the commands from the repository root unless noted.

### 1. Clone and install

```bash
git clone https://github.com/ajitjaat94/LeadFlow-CRM.git
cd LeadFlow-CRM
npm install --prefix server
npm install --prefix client
```

### 2. Configure environment variables

**macOS / Linux**

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

**Windows PowerShell**

```powershell
Copy-Item server/.env.example server/.env
Copy-Item client/.env.example client/.env
```

| File | Key | Example or purpose |
| --- | --- | --- |
| `server/.env` | `PORT` | `3000` |
| `server/.env` | `MONGO_URI` | `mongodb://127.0.0.1:27017/leadflow` for local MongoDB, or your hosted connection string |
| `server/.env` | `ACCESS_TOKEN_SECRET` | A strong, unique secret for signing access tokens |
| `server/.env` | `REFRESH_TOKEN_SECRET` | A different strong secret for refresh tokens |
| `client/.env` | `VITE_API_URL` | `http://127.0.0.1:3000/api` |

Keep database credentials and token secrets out of Git. If you change the API port, update `VITE_API_URL` to match.

### 3. Start the API and frontend

Run these commands in **separate terminals** from the repository root:

```bash
npm run dev --prefix server
npm run dev --prefix client
```

Open the frontend URL printed by Vite. To check the API independently, open `http://127.0.0.1:3000/` with the default port.

## 🗂️ Project structure

```text
client/src/       React pages, components, and API client
server/src/       Express routes, controllers, middleware, and MongoDB models
API_ENDPOINTS.md  API reference and request examples
LICENSE           MIT license
```

## 💬 Feedback and contributions

If something breaks or a workflow feels awkward, [open an issue](https://github.com/ajitjaat94/LeadFlow-CRM/issues) with the steps you took and what you expected. Please use sample data and leave out customer details, passwords, and API keys.

Before submitting a frontend change, run `npm run lint --prefix client` and `npm run build --prefix client`.

## License

[MIT](./LICENSE) · Built by [Ajit Bijarniya](https://ajitonix.com/)

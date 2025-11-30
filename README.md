# Discord Account Manager - Web Application

![Discord Account Manager](https://img.shields.io/badge/Discord-Account%20Manager-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

## 🚀 Features

- ✅ **User Authentication** - Secure register & login system with JWT
- 📊 **Dashboard** - Real-time statistics and overview
- 👥 **Account Management** - Add, edit, delete Discord accounts
- 🔍 **Token Verification** - Verify Discord tokens validity
- 📥 **Bulk Import** - Import multiple accounts at once
- 🎨 **Modern UI** - Beautiful dark theme with animations
- 📱 **Responsive Design** - Works on all devices
- 🔒 **Secure** - Password hashing with bcrypt
- 🚄 **Fast** - Optimized performance

## 📋 Prerequisites

- Node.js 18 or higher
- MongoDB (local or cloud)
- npm or yarn

## 🛠️ Installation

### Local Development

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd discord-account-manager-web
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` file:
   ```env
   PORT=3000
   MONGODB_URI=mongodb://localhost:27017/discord-account-manager
   JWT_SECRET=your-super-secret-jwt-key
   SESSION_SECRET=your-session-secret
   NODE_ENV=development
   ```

4. **Start MongoDB** (if using local)
   ```bash
   mongod
   ```

5. **Run the application**
   ```bash
   npm start
   ```
   
   For development with auto-reload:
   ```bash
   npm run dev
   ```

6. **Access the application**
   Open your browser and go to: `http://localhost:3000`

## 🚂 Deploy to Railway.com

### Step 1: Prepare Your Project

1. Initialize git repository (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Push to GitHub/GitLab:
   ```bash
   git remote add origin <your-repo-url>
   git push -u origin main
   ```

### Step 2: Deploy on Railway

1. **Go to [Railway.app](https://railway.app/)**

2. **Sign up / Login** with GitHub

3. **Create New Project**
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Choose your repository

4. **Add MongoDB Database**
   - Click "New" → "Database" → "Add MongoDB"
   - Railway will automatically create a MongoDB instance

5. **Configure Environment Variables**
   Go to your service → Variables → Add these:
   ```
   NODE_ENV=production
   JWT_SECRET=<generate-random-string>
   SESSION_SECRET=<generate-random-string>
   MONGODB_URI=${{MongoDB.MONGO_URL}}
   ```
   
   Note: `MONGODB_URI` will automatically use Railway's MongoDB connection string

6. **Deploy**
   - Railway will automatically deploy your app
   - Wait for the build to complete
   - Your app will be live at: `https://your-app.railway.app`

### Step 3: Generate Secrets

Generate secure random strings for production:

```bash
# On Linux/Mac
openssl rand -base64 32

# On Windows (PowerShell)
[Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Maximum 256 }))
```

Use these for `JWT_SECRET` and `SESSION_SECRET`

## 📖 Usage

### Register Account
1. Open the application
2. Click "Register here"
3. Fill in username, email, and password
4. Click "Register"

### Add Discord Account
1. Login to your account
2. Go to "Accounts" page
3. Click "Add Account"
4. Enter your Discord token
5. (Optional) Add email, username, and notes
6. Click "Add Account"

### Bulk Import
1. Go to "Accounts" page
2. Click "Bulk Import"
3. Paste Discord tokens (one per line)
4. Click "Import Accounts"

### Verify Accounts
- **Single Account**: Click "Verify" button on account card
- **All Accounts**: Click "Verify All" button

## 🔑 How to Get Discord Token

⚠️ **Warning**: Never share your Discord token with anyone!

1. Open Discord (web or desktop)
2. Press `Ctrl + Shift + I` (or `Cmd + Option + I` on Mac)
3. Go to "Console" tab
4. Paste this code:
   ```javascript
   (webpackChunkdiscord_app.push([[''],{},e=>{m=[];for(let c in e.c)m.push(e.c[c])}]),m).find(m=>m?.exports?.default?.getToken!==void 0).exports.default.getToken()
   ```
5. Copy the token (without quotes)

## 🛡️ Security

- Passwords are hashed using bcrypt
- JWT tokens for authentication
- Session management
- Input validation
- XSS protection
- CORS enabled

## 🎨 Tech Stack

**Backend:**
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- bcrypt

**Frontend:**
- Vanilla JavaScript (SPA)
- Modern CSS with CSS Variables
- Font Awesome Icons
- Google Fonts (Inter)

## 📝 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/update-profile` - Update profile
- `PUT /api/auth/change-password` - Change password

### Accounts
- `GET /api/accounts` - Get all accounts
- `GET /api/accounts/:id` - Get single account
- `POST /api/accounts` - Add new account
- `PUT /api/accounts/:id` - Update account
- `DELETE /api/accounts/:id` - Delete account
- `POST /api/accounts/:id/verify` - Verify account token
- `POST /api/accounts/bulk-import` - Bulk import accounts
- `POST /api/accounts/verify-all` - Verify all accounts

### Dashboard
- `GET /api/dashboard/stats` - Get dashboard statistics
- `GET /api/dashboard/activity` - Get recent activity

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License.

## ⚠️ Disclaimer

This tool is for educational purposes only. Use at your own risk. The developers are not responsible for any misuse of this application.

## 🐛 Issues

If you encounter any issues, please report them on the [Issues](https://github.com/your-repo/issues) page.

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

Made with ❤️ by Discord Account Manager Team
